pipeline {
    agent any

    environment {
        PATH = "/opt/homebrew/bin:/Applications/Docker.app/Contents/Resources/bin:/usr/local/bin:${env.PATH}"
        PYTHON = '/opt/homebrew/bin/python3'
        VENV_DIR = '.venv'
        VENV_PYTHON = '.venv/bin/python'
        DOCKER = '/Applications/Docker.app/Contents/Resources/bin/docker'
        TRIVY = '/opt/homebrew/bin/trivy'
        IMAGE_NAME = 'jenkins-devops-app'
        CONTAINER_NAME = 'jenkins-devops-app'
        HOST_PORT = '5001'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code is retrieved from GitHub by Jenkins SCM.'
            }
        }

        stage('Check Python and Docker') {
            steps {
                sh '''
                    "$PYTHON" --version
                    "$PYTHON" -m pip --version
                    "$DOCKER" --version
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    if [ ! -x "$VENV_PYTHON" ]; then
                        "$PYTHON" -m venv "$VENV_DIR"
                    fi
                    "$VENV_PYTHON" -m pip install --upgrade pip
                    "$VENV_PYTHON" -m pip install -r requirements.txt
                '''
            }
        }

        stage('Code Quality Check') {
            steps {
                sh '"$VENV_PYTHON" -m ruff check app.py test_app.py'
            }
        }

        stage('Run Tests with Coverage') {
            steps {
                sh '"$VENV_PYTHON" -m pytest --cov=app --cov-report=term-missing --cov-report=xml:coverage.xml --junitxml=test-results.xml -v'
            }
        }

        stage('Dependency Security Audit') {
            steps {
                sh '"$VENV_PYTHON" -m pip_audit -r requirements.txt'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '"$DOCKER" build -t "$IMAGE_NAME" .'
            }
        }

        stage('Deploy Docker Container') {
            steps {
                sh '''
                    "$DOCKER" rm -f "$CONTAINER_NAME" >/dev/null 2>&1 || true
                    "$DOCKER" run -d --name "$CONTAINER_NAME" -p "${HOST_PORT}:5000" --restart unless-stopped "$IMAGE_NAME"
                '''
            }
        }

        stage('Trivy Security Scan') {
            steps {
                sh '''
                    echo "Running Trivy vulnerability scan..."
                    if [ -x "$TRIVY" ]; then
                        "$TRIVY" image --scanners vuln --severity HIGH,CRITICAL --exit-code 0 --no-progress "$IMAGE_NAME"
                    elif command -v trivy >/dev/null 2>&1; then
                        trivy image --scanners vuln --severity HIGH,CRITICAL --exit-code 0 --no-progress "$IMAGE_NAME"
                    else
                        echo "ERROR: Trivy is not installed. Install it on macOS with: brew install trivy"
                        exit 1
                    fi
                '''
            }
        }

        stage('Pipeline Complete') {
            steps {
                echo 'CI pipeline completed successfully!'
            }
        }
    }

    post {
        always {
            script {
                if (fileExists('test-results.xml')) {
                    junit testResults: 'test-results.xml',
                          allowEmptyResults: true
                }

                if (fileExists('coverage.xml')) {
                    archiveArtifacts artifacts: 'coverage.xml',
                                     allowEmptyArchive: true
                }
            }
        }

        success {
            echo 'SUCCESS: Quality checks, tests, dependency audit, and Docker build passed.'
        }

        failure {
            echo 'FAILED: Check Console Output to identify the failing stage.'
        }
    }
}
