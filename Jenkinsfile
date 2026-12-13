pipeline {
    agent { label 'ocp-cli' }

    options {
        skipDefaultCheckout()
        disableConcurrentBuilds()
        timeout(time: 10, unit: 'MINUTES')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate VM manifest') {
            steps {
                sh '''
                    set -eu
                    bash -n scripts/init-datavg.sh

                    mkdir -p build
                    python3 scripts/render.py vm.json > build/vm.yaml

                    if ! diff -u deploy/vm.yaml build/vm.yaml; then
                        echo 'deploy/vm.yaml을 다시 생성해 Git에 커밋하세요.'
                        exit 1
                    fi
                '''
            }
        }
    }
}