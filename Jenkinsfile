pipeline {
    agent {
        // ใช้ tag ที่ตรงกับเวอร์ชัน @playwright/test ใน package.json
        docker {
            image 'mcr.microsoft.com/playwright:v1.65.2-noble'
            args '--ipc=host'
        }
    }

    options {
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
    }

    triggers {
       // ตั้งเวลาให้รันทุกวัน (เช่น ตี 2 ตามเวลาไทย)
        cron('TZ=Asia/Bangkok\n0 2 * * *')
    }

    environment {
        CI = 'true'
    }

    stages {
        // ดึง code จาก repo มา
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

            // ล้างไฟล์ temp, report, cache และ node_modules ใน workspace หลังรันเสร็จ
            sh '''
                rm -rf playwright-report test-results blob-report .npm-cache .home node_modules
                rm -rf /tmp/playwright* /tmp/.org.chromium.Chromium.* 2>/dev/null || true
            '''
        }
    }
}
