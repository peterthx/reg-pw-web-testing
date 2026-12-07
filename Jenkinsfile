pipeline {
    agent any

    environment {
        CI = 'true'
        // ใส่ตัวแปรที่เทสต์ต้องใช้ (หรือดึงจาก Jenkins Credentials)
        BASE_URL = 'https://github.com/peterthx/reg-pw-web-testing.git'
    }

    stages {
        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Install Playwright Browsers') {
            steps {
                // ติดตั้ง Chromium (ใช้ cache เดิมถ้าเวอร์ชันไม่เปลี่ยน)
                sh 'npx playwright install chromium'
            }
        }

        stage('Run Playwright Tests') {
            steps {
                sh 'npx playwright test'
            }
        }
    }

    post {
        always {
            // 1. เก็บผลเทสต์และ Report เข้าระบบ Jenkins ก่อนลบไฟล์ใน workspace
            junit testResults: 'test-results/junit.xml',
                  allowEmptyResults: true

            archiveArtifacts artifacts: 'playwright-report/**, test-results/**',
                             allowEmptyArchive: true

            // 2. ล้างไฟล์ temp, report เก่า และ cache หลังรันเสร็จ
            sh '''
                rm -rf playwright-report test-results blob-report .npm-cache node_modules
                rm -rf /tmp/playwright* /tmp/.org.chromium.Chromium.* 2>/dev/null || true
                npm cache clean --force || true
            '''
        }
    }
}
