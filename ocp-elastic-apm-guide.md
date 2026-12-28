# OCP 애플리케이션 Elastic APM 구성 가이드

기존 EFK 클러스터(master 3, hot 3, warm 2)를 그대로 쓰면서, OCP에서 실행 중인 Java 앱에 APM을 적용하는 절차입니다.

- 기준 버전: Elasticsearch 8.15 이상 또는 9.x
- 앱 배포 방식: Helm
- 인증: 토큰 없이 시작하고, 운영 적용 전에 추가 ([7장](#7-운영-적용-전-토큰-추가))
- 이 문서의 명령과 YAML은 실제 클러스터에서 실행해 본 것이 아닙니다. 개발 환경에서 먼저 확인하세요.

## 바꿔 써야 하는 값

| 표기 | 의미 |
|---|---|
| `my-app` | 앱이 있는 namespace |
| `order-app` | 앱의 Deployment 이름 |
| `<릴리스명>` | Helm 릴리스 이름 (`helm list -n my-app`) |
| `<ES 버전>` | 기존 Elasticsearch 버전 |
| `<에이전트 버전>` | `apm-agent-java` 이미지 태그 (ES 버전과 다름) |
| `hot1`, `hot2`, `hot3` | Elasticsearch hot 노드 주소 |

---

## 1. 전체 구조

```text
[OCP]
  앱 Pod (Java + APM 에이전트)
      | 트레이스, 메트릭 (8200)
      v
  APM Server (OCP 컨테이너 또는 VM)
      | 9200
      v
[기존 Elasticsearch]
  hot 3대 --(ILM)--> warm 2대      master 3대
      ^
      |
  Kibana (Applications/APM 메뉴)

  * 로그는 지금처럼 Fluentd가 Elasticsearch로 전송
```

| 구성요소 | 작업 |
|---|---|
| Elasticsearch, Kibana, Fluentd | 기존 것 사용 |
| APM Server | 새로 설치 |
| APM 에이전트(jar) | 앱 Pod에 추가 |

에이전트는 Elasticsearch에 직접 저장하지 못하므로 APM Server가 꼭 필요합니다.

### 이미지 위치

| 용도 | 이미지 |
|---|---|
| APM Server | `docker.elastic.co/apm/apm-server:<ES 버전>` |
| Java 에이전트 | `docker.elastic.co/observability/apm-agent-java:<에이전트 버전>` |

태그 목록은 `www.docker.elastic.co`에서 확인합니다. 폐쇄망이면 사내 레지스트리로 옮깁니다.

```bash
# 인터넷 되는 PC
podman pull --platform linux/amd64 docker.elastic.co/apm/apm-server:<ES 버전>
podman save -o apm-server.tar docker.elastic.co/apm/apm-server:<ES 버전>

# 내부망 PC
podman load -i apm-server.tar
podman tag docker.elastic.co/apm/apm-server:<ES 버전> registry.example.com/elastic/apm-server:<ES 버전>
podman login registry.example.com
podman push registry.example.com/elastic/apm-server:<ES 버전>
```

---

## 2. 사전 확인

Kibana Dev Tools에서 실행합니다.

```text
GET /
GET _cat/nodes?v&h=name,node.role,version,heap.percent,disk.used_percent
GET _cat/nodeattrs?v
```

### 버전

| 버전 | 할 일 |
|---|---|
| 8.15 이상, 9.x | 바로 진행 |
| 8.0 ~ 8.14 | Kibana Integrations → Elastic APM에서 자산(assets) 먼저 설치 |
| 7.x | 설정 방식이 다르므로 업그레이드 먼저 권장 |
| OpenSearch, OCP 로깅 내장 Elasticsearch | 이 문서를 그대로 적용할 수 없음 |

### 노드 역할

| `node.role` 표시 | 의미 |
|---|---|
| hot은 `h`, warm은 `w` 포함 | 정상. APM 데이터가 hot 노드에 저장됨 |
| 모두 `d` 포함 | `node.attr` 방식일 수 있음. APM 데이터가 warm에도 저장될 수 있어 [6장](#6-보관-주기-설정-ilm-선택)의 할당 조건 필요 |

hot 노드에 `i`(ingest)와 `s`(content) 역할도 있는지 확인합니다.

### 네트워크

| 출발 | 도착 | 포트 |
|---|---|---|
| 앱 Pod | APM Server | 8200 |
| APM Server (OCP면 worker 노드) | Elasticsearch hot 노드 | 9200 |

---

## 3. Elasticsearch 접속용 API Key 만들기

APM Server가 Elasticsearch에 저장할 때 씁니다. Kibana Dev Tools에서 관리자 계정으로 실행합니다.

```text
POST /_security/api_key
{
  "name": "apm-server-01",
  "role_descriptors": {
    "apm_writer": {
      "cluster": ["monitor"],
      "index": [{
        "names": ["traces-apm*", "logs-apm*", "metrics-apm*"],
        "privileges": ["auto_configure", "create_doc"]
      }]
    },
    "apm_sourcemap": {
      "index": [{ "names": [".apm-source-map"], "privileges": ["read"] }]
    },
    "apm_agentcfg": {
      "index": [{
        "names": [".apm-agent-configuration"],
        "privileges": ["read"],
        "allow_restricted_indices": true
      }]
    }
  }
}
```

응답의 `id`와 `api_key`를 `id:api_key` 형태로 이어서 사용합니다. `encoded` 값은 쓰지 않습니다.

Elasticsearch가 HTTPS라면 CA 인증서도 준비합니다. 자동 보안 설정이면 노드의 `/etc/elasticsearch/certs/http_ca.crt`이고, 아니면 `kibana.yml`의 `elasticsearch.ssl.certificateAuthorities` 경로를 참고합니다.

---

## 4. APM Server 설치

이미 설치했다면 4-3의 확인만 합니다.

| 상황 | 권장 |
|---|---|
| 모니터링할 앱이 모두 한 OCP 클러스터에 있음 | 4-1. OCP 컨테이너 |
| 여러 클러스터나 VM 앱도 수집, 또는 worker → 9200 불가 | 4-2. VM |

### 4-1. OCP 컨테이너로 설치

```bash
oc new-project apm
oc create secret generic apm-server-secret -n apm \
  --from-literal=ES_API_KEY='<id>:<api_key>'
oc create configmap es-ca -n apm --from-file=es-ca.crt
```

`apm-server.yaml`로 저장합니다.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: apm-server-config
  namespace: apm
data:
  apm-server.yml: |
    apm-server:
      host: "0.0.0.0:8200"
    output.elasticsearch:
      hosts: ["https://hot1:9200", "https://hot2:9200", "https://hot3:9200"]
      api_key: "${ES_API_KEY}"
      ssl.certificate_authorities: ["/etc/es-ca/es-ca.crt"]
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: apm-server
  namespace: apm
spec:
  replicas: 2
  selector:
    matchLabels:
      app: apm-server
  template:
    metadata:
      labels:
        app: apm-server
    spec:
      containers:
        - name: apm-server
          image: docker.elastic.co/apm/apm-server:<ES 버전>
          ports:
            - containerPort: 8200
          envFrom:
            - secretRef:
                name: apm-server-secret
          readinessProbe:
            httpGet:
              path: /
              port: 8200
          resources:
            requests:
              cpu: 500m
              memory: 1Gi
            limits:
              memory: 2Gi
          volumeMounts:
            - name: config
              mountPath: /usr/share/apm-server/apm-server.yml
              subPath: apm-server.yml
            - name: es-ca
              mountPath: /etc/es-ca
      volumes:
        - name: config
          configMap:
            name: apm-server-config
        - name: es-ca
          configMap:
            name: es-ca
---
apiVersion: v1
kind: Service
metadata:
  name: apm-server
  namespace: apm
spec:
  selector:
    app: apm-server
  ports:
    - port: 8200
      targetPort: 8200
```

```bash
oc apply -f apm-server.yaml
oc rollout status deploy/apm-server -n apm
```

앱에서 쓸 주소: `http://apm-server.apm.svc:8200`

Elasticsearch가 HTTP라면 `hosts`를 `http://`로 바꾸고, `ssl` 줄과 `es-ca` 관련 볼륨을 뺍니다.

### 4-2. VM에 설치 (RHEL 계열)

```bash
VER=<ES 버전>
sudo rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch
curl -L -O https://artifacts.elastic.co/downloads/apm-server/apm-server-${VER}-x86_64.rpm
sudo rpm -vi apm-server-${VER}-x86_64.rpm

# CA 인증서
sudo mkdir -p /etc/apm-server/certs
sudo cp ca.crt /etc/apm-server/certs/es-ca.crt
sudo chown -R root:apm-server /etc/apm-server/certs
sudo chmod 750 /etc/apm-server/certs
sudo chmod 640 /etc/apm-server/certs/es-ca.crt

# 방화벽
sudo firewall-cmd --permanent --add-port=8200/tcp
sudo firewall-cmd --reload
```

`/etc/apm-server/apm-server.yml`:

```yaml
apm-server:
  host: "0.0.0.0:8200"

output.elasticsearch:
  hosts: ["https://hot1:9200", "https://hot2:9200", "https://hot3:9200"]
  api_key: "<id>:<api_key>"
  ssl.certificate_authorities: ["/etc/apm-server/certs/es-ca.crt"]
```

```bash
sudo chown apm-server:apm-server /etc/apm-server/apm-server.yml
sudo chmod 600 /etc/apm-server/apm-server.yml
sudo -u apm-server apm-server test config -c /etc/apm-server/apm-server.yml
sudo -u apm-server apm-server test output -c /etc/apm-server/apm-server.yml
sudo systemctl enable --now apm-server
```

앱에서 쓸 주소: `http://<VM 주소>:8200`

### 4-3. Elasticsearch 연결 확인

앱 namespace에서 APM Server에 접속되는지 봅니다. `200`이면 정상입니다.

```bash
oc run apm-test -n my-app --rm -it --restart=Never \
  --image=registry.access.redhat.com/ubi9/ubi -- \
  curl -s -o /dev/null -w "%{http_code}\n" http://apm-server.apm.svc:8200/
```

시험 데이터를 보내 저장까지 확인합니다. OCP에 설치했다면 다른 터미널에서 `oc port-forward svc/apm-server 8200:8200 -n apm`을 먼저 실행합니다.

```bash
cat > /tmp/apm-test.ndjson <<'EOF'
{"metadata":{"service":{"name":"apm-install-test","environment":"poc","agent":{"name":"java","version":"1.0.0"}}}}
{"transaction":{"id":"0123456789abcdef","trace_id":"0123456789abcdef0123456789abcdef","name":"GET /test","type":"request","duration":32.5,"result":"HTTP 2xx","outcome":"success","span_count":{"started":0}}}
EOF

curl -i -X POST http://localhost:8200/intake/v2/events \
  -H "Content-Type: application/x-ndjson" \
  --data-binary @/tmp/apm-test.ndjson
```

`202 Accepted`가 나오면 10초쯤 뒤 Dev Tools에서 조회합니다. 1건이 나오면 연결이 완료된 것입니다.

```text
GET traces-apm*/_search?q=service.name:apm-install-test
GET _cat/shards/.ds-traces-apm*?v&h=index,shard,prirep,node
```

---

## 5. 앱에 APM 에이전트 넣기 (Helm)

initContainer가 jar를 공유 볼륨에 복사하고, 앱이 `JAVA_TOOL_OPTIONS`로 읽습니다. 앱 소스 수정이나 이미지 재빌드는 필요 없습니다.

`values.yaml`에만 적으면 템플릿이 그 값을 읽지 않아 적용되지 않습니다. 템플릿도 함께 수정합니다.

### 5-1. 백업과 현재 상태 확인

차트 폴더(`Chart.yaml`이 있는 곳)에서 실행합니다. 백업은 `templates` 폴더 밖에 둡니다.

```bash
cp templates/deployment.yaml ../deployment.yaml.bak
cp values.yaml ../values.yaml.bak
helm list -n my-app
grep -nE "env:|volumeMounts|volumes:|containers:|JAVA_TOOL_OPTIONS" templates/deployment.yaml values.yaml
```

### 5-2. values.yaml 맨 아래에 추가

```yaml
apm:
  enabled: true
  image: docker.elastic.co/observability/apm-agent-java:<에이전트 버전>
  serverUrl: "http://apm-server.apm.svc:8200"
  serviceName: "order-app"
  environment: "dev"
```

### 5-3. templates/deployment.yaml에 4곳 추가

`★` 표시가 추가할 부분입니다. 아래는 기존에 `env`, `volumeMounts`, `volumes`가 없는 경우입니다.

```gotemplate
    spec:
      # ★① containers 바로 위
      {{- if .Values.apm.enabled }}
      initContainers:
        - name: copy-apm-agent
          image: {{ .Values.apm.image | quote }}
          command: ["cp", "/usr/agent/elastic-apm-agent.jar", "/apm/"]
          volumeMounts:
            - name: apm-agent
              mountPath: /apm
      {{- end }}
      containers:
        - name: {{ .Chart.Name }}      # 기존 그대로
          image: ...                   # 기존 그대로
          {{- if .Values.apm.enabled }}
          # ★② 환경변수
          env:
            - name: JAVA_TOOL_OPTIONS
              value: "-javaagent:/apm/elastic-apm-agent.jar"
            - name: ELASTIC_APM_SERVER_URL
              value: {{ .Values.apm.serverUrl | quote }}
            - name: ELASTIC_APM_SERVICE_NAME
              value: {{ .Values.apm.serviceName | quote }}
            - name: ELASTIC_APM_ENVIRONMENT
              value: {{ .Values.apm.environment | quote }}
          # ★③ jar 볼륨 연결
          volumeMounts:
            - name: apm-agent
              mountPath: /apm
          {{- end }}
      {{- if .Values.apm.enabled }}
      # ★④ containers와 같은 들여쓰기
      volumes:
        - name: apm-agent
          emptyDir: {}
      {{- end }}
```

### 5-4. 이미 같은 항목이 있을 때

| 현재 모습 | 방법 |
|---|---|
| `env:`, `volumeMounts:`, `volumes:` 아래에 목록이 있음 | 제목 줄은 빼고 `- name:` 항목만 추가 |
| `JAVA_TOOL_OPTIONS`가 이미 있음 | 기존 값 뒤에 한 칸 띄우고 `-javaagent:/apm/elastic-apm-agent.jar` 추가 |
| `{{- with .Values.volumeMounts }}` 형태 | 템플릿의 ③, ④는 빼고 `values.yaml`에 추가 (아래) |

기존 `env`에 추가하는 예:

```gotemplate
          env:
            - name: DB_HOST            # 기존
              value: "mydb"
            {{- if .Values.apm.enabled }}
            - name: JAVA_TOOL_OPTIONS  # 추가
              value: "-javaagent:/apm/elastic-apm-agent.jar"
            - name: ELASTIC_APM_SERVER_URL
              value: {{ .Values.apm.serverUrl | quote }}
            - name: ELASTIC_APM_SERVICE_NAME
              value: {{ .Values.apm.serviceName | quote }}
            - name: ELASTIC_APM_ENVIRONMENT
              value: {{ .Values.apm.environment | quote }}
            {{- end }}
```

`values.yaml`의 `volumes`, `volumeMounts`에 넣는 예:

```yaml
volumes:
  - name: apm-agent
    emptyDir: {}
volumeMounts:
  - name: apm-agent
    mountPath: /apm
```

### 5-5. 배포 전 검사

```bash
helm lint .
helm template <릴리스명> . -f values.yaml > /tmp/result.yaml
grep -nE "initContainers:|env:|volumeMounts:|volumes:|apm-agent|ELASTIC_APM" /tmp/result.yaml
```

앱의 Deployment에서 확인할 것:

- [ ] `initContainers:`, `volumes:`가 각각 1번
- [ ] 앱 컨테이너의 `env:`가 1번
- [ ] `volumeMounts:`가 2번 (initContainer, 앱 컨테이너)

중복되면 기존 설정이 사라질 수 있으므로 하나로 합칩니다.

### 5-6. 배포

평소 쓰는 다른 `-f` 파일이나 `--set` 옵션이 있으면 똑같이 붙입니다. Argo CD를 쓰면 Git에 커밋합니다.

```bash
helm upgrade <릴리스명> . -n my-app -f values.yaml
oc rollout status deploy/order-app -n my-app
```

### 5-7. 적용 확인

```bash
oc exec deploy/order-app -n my-app -- ls -l /apm
oc logs deploy/order-app -n my-app | grep -iE "JAVA_TOOL_OPTIONS|elastic.apm"
```

- [ ] `/apm/elastic-apm-agent.jar` 파일이 있음
- [ ] 로그에 `Picked up JAVA_TOOL_OPTIONS: -javaagent:...`가 보임
- [ ] 앱을 몇 번 호출하고 1분쯤 뒤 Kibana Applications(APM) 메뉴에 서비스가 보임 (조회 기간 최근 15분)

### 5-8. 되돌리기

```bash
helm rollback <릴리스명> -n my-app
```

또는 `values.yaml`에서 `apm.enabled: false`로 바꿔 다시 배포합니다. 단, 5-4에서 `values.yaml`에 직접 넣은 볼륨이나 기존 `JAVA_TOOL_OPTIONS`에 이어 붙인 값은 따로 지워야 합니다. `JAVA_TOOL_OPTIONS`에 `-javaagent`가 남은 채 jar가 없으면 앱이 기동되지 않습니다.

### 참고: 템플릿을 수정할 수 없을 때

앱 이미지에 jar를 넣고, 환경변수 4개만 설정합니다.

```dockerfile
FROM docker.elastic.co/observability/apm-agent-java:<에이전트 버전> AS apm

FROM <기존 앱 이미지>
COPY --from=apm --chmod=644 /usr/agent/elastic-apm-agent.jar /apm/elastic-apm-agent.jar
```

---

## 6. 보관 주기 설정 (ILM, 선택)

트레이스는 기본 정책에서 10일 후 삭제됩니다. 더 오래 보관하며 warm 노드를 쓰려면 정책을 만듭니다.

```text
PUT _ilm/policy/custom-traces-apm-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": { "max_primary_shard_size": "50gb", "max_age": "1d" },
          "set_priority": { "priority": 100 }
        }
      },
      "warm": {
        "min_age": "3d",
        "actions": {
          "forcemerge": { "max_num_segments": 1 },
          "set_priority": { "priority": 50 }
        }
      },
      "delete": { "min_age": "14d", "actions": { "delete": {} } }
    }
  }
}
```

아래 PUT은 덮어쓰기이므로 `GET _component_template/traces-apm@custom`으로 기존 내용을 먼저 확인합니다.

```text
PUT _component_template/traces-apm@custom
{
  "template": {
    "settings": {
      "index.lifecycle.name": "custom-traces-apm-policy",
      "index.lifecycle.prefer_ilm": true
    }
  }
}

POST traces-apm-default/_rollover
```

- `prefer_ilm`은 8.15.1 이상에서 필요합니다. 그보다 낮은 버전이면 뺍니다.
- 하루 유입량이 적으면 `max_age`를 7d 정도로 늘립니다.
- `node.attr` 방식이면 settings에 `"index.routing.allocation.require.<속성명>": "hot"`을 추가하고, warm 단계에 `allocate`로 warm 조건을 넣고 `migrate`를 끕니다.

### 저장 용량 어림 계산

`초당 요청 수 × 샘플링 비율 × 요청당 이벤트 수 × 약 1KB × 86,400 × 보관일 × 2(복제본)`

예: 100 TPS, 샘플링 10%, 요청당 10개 이벤트, 14일 → 약 240GB. 이벤트 크기 1KB는 가정이고 메트릭은 제외한 값이므로 PoC에서 하루 실측한 뒤 확정합니다.

샘플링 비율은 앱의 환경변수 `ELASTIC_APM_TRANSACTION_SAMPLE_RATE`로 조정합니다(기본 1.0, 운영은 0.1 정도에서 시작).

---

## 7. 운영 적용 전: 토큰 추가

토큰은 앱이 APM Server에 데이터를 보낼 때 쓰는 공용 비밀번호입니다. 없으면 8200에 접속할 수 있는 누구나 데이터를 보낼 수 있습니다. 직접 임의의 값을 만들어 양쪽에 똑같이 넣습니다.

| 이름 | 쓰이는 구간 | 만드는 곳 |
|---|---|---|
| Secret Token | 앱 → APM Server | 직접 생성 |
| API Key | APM Server → Elasticsearch | Kibana Dev Tools |

데이터가 끊기지 않도록 **앱에 먼저** 넣고 APM Server에 나중에 넣습니다.

**① 토큰 생성과 앱 Secret 등록**

```bash
TOKEN=$(openssl rand -hex 32)
oc create secret generic apm-token -n my-app --from-literal=secret-token="$TOKEN"
```

**② 템플릿의 `ELASTIC_APM_*` 옆에 추가한 뒤 배포**

```yaml
            - name: ELASTIC_APM_SECRET_TOKEN
              valueFrom:
                secretKeyRef:
                  name: apm-token
                  key: secret-token
```

**③ APM Server에 등록** (OCP 설치 기준)

```bash
TOKEN=$(oc get secret apm-token -n my-app -o jsonpath='{.data.secret-token}' | base64 -d)
oc set data secret/apm-server-secret -n apm SECRET_TOKEN="$TOKEN"
oc edit cm apm-server-config -n apm
```

`apm-server.yml`에 `auth`를 추가합니다.

```yaml
apm-server:
  host: "0.0.0.0:8200"
  auth:
    secret_token: "${SECRET_TOKEN}"
```

```bash
oc rollout restart deploy/apm-server -n apm
```

VM 설치라면 `/etc/apm-server/apm-server.yml`의 `secret_token`에 값을 직접 넣고 `sudo systemctl restart apm-server`를 실행합니다. 8200이 클러스터 밖에 열려 있다면 HTTPS도 적용합니다.

---

## 8. 문제 해결

| 증상 | 확인할 것 |
|---|---|
| `Init:ImagePullBackOff` | 에이전트 이미지 주소, 태그, 레지스트리 인증, 방화벽 |
| `CreateContainerConfigError` | `ELASTIC_APM_SECRET_TOKEN`이 있는데 `apm-token` Secret이 없음 |
| `Error opening zip file` | jar 경로 또는 볼륨 마운트 |
| `OOMKilled` | 메모리 limit을 100~200MB 늘림 |
| Helm 배포 후 아무 변화 없음 | `helm template` 결과에 `initContainers`가 있는지, `apm.enabled`가 `true`인지 |
| jar는 적용됐는데 Kibana에 안 보임 | 앱 로그의 `elastic.apm` 오류, 8200 NetworkPolicy, Kibana 조회 기간 |
| 앱 로그에 `401` | 앱과 APM Server의 토큰이 다름 |
| APM Server 로그에 `401`, `403` | API Key 형식(`id:api_key`) 또는 권한 |
| `x509: unknown authority` | Elasticsearch CA 인증서가 다름 |

```bash
oc get pods -n my-app
oc describe pod <Pod 이름> -n my-app
oc logs <Pod 이름> -n my-app -c copy-apm-agent
oc logs deploy/apm-server -n apm
```

---

## 참고 문서

- [APM Server binary 시작하기](https://www.elastic.co/docs/solutions/observability/apm/get-started-apm-server-binary)
- [API Key로 접근 권한 부여](https://www.elastic.co/docs/solutions/observability/apm/grant-access-using-api-keys)
- [Java 에이전트 지원 기술](https://www.elastic.co/docs/reference/apm/agents/java/supported-technologies)
- [APM 인덱스 수명 주기 관리](https://www.elastic.co/guide/en/apm/server/current/ilm-reference.html)
- [Elastic Support Matrix](https://www.elastic.co/support/matrix)
