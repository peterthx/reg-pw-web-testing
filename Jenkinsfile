pipeline {
    agent {
        docker {
            // ใช้ tag ที่ตรงกับเวอร์ชัน @playwright/test ใน package.json
            image 'mcr.microsoft.com/playwright:v1.65.2-noble'
            args '--ipc=host'
    }

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Install dependencies') {
            steps {
                sh '''
                    export HOME="$WORKSPACE/.home"
                    mkdir -p "$HOME" "$WORKSPACE/.npm-cache" "$WORKSPACE/test-results"
                    npm ci --cache "$WORKSPACE/.npm-cache"
                '''
            }
        }

        stage('Run regression tests') {
            steps {
                sh 'npx playwright test'
            }
        }
    }

    post {
        always {
            junit testResults: 'test-results/junit.xml',
                  allowEmptyResults: true

            archiveArtifacts artifacts: 'playwright-report/**, test-results/**',
                             allowEmptyArchive: true
        }
    }
}
