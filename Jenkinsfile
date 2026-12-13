pipeline {
    // Publish Allure on the agent, outside the Playwright test container.
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
    }

    triggers {
        cron('TZ=Asia/Bangkok\n0 2 * * *')
    }

    environment {
        CI = 'true'
        REPORTS_CLEANED = 'false'
    }

    stages {
        stage('Checkout and prepare') {
            steps {
                checkout scm
                // Do not publish results left behind by a previous build.
                sh 'rm -rf -- allure-results allure-report playwright-report test-results blob-report'
                script {
                    env.REPORTS_CLEANED = 'true'
                }
            }
        }

        stage('Playwright regression') {
            agent {
                docker {
                    // Keep this version aligned with @playwright/test in package-lock.json.
                    image 'mcr.microsoft.com/playwright:v1.65.2-noble'
                    args '--ipc=host'
                    reuseNode true
                }
            }

            stages {
                stage('Install dependencies') {
                    steps {
                        sh '''#!/bin/sh
                            set -eu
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
        }
    }

    post {
        always {
            script {
                if (env.REPORTS_CLEANED != 'true') {
                    echo 'Workspace preparation failed; skip publishing potentially stale results.'
                } else {
                    try {
                        junit testResults: 'test-results/junit.xml', allowEmptyResults: true
                    } finally {
                        try {
                            int hasAllureResults = sh(
                                script: "find allure-results -maxdepth 1 -type f -name '*-result.json' -print -quit 2>/dev/null | grep -q .",
                                returnStatus: true
                            )
                            if (hasAllureResults == 0) {
                                // The Allure 3 CLI must be available on this agent's PATH.
                                allure allureVersion: '3',
                                       includeProperties: false,
                                       results: [[path: 'allure-results']]
                            } else {
                                echo 'No Allure test results were produced.'
                            }
                        } finally {
                            try {
                                archiveArtifacts artifacts: 'playwright-report/**, test-results/**, allure-results/**',
                                                 allowEmptyArchive: true
                            } finally {
                                sh 'rm -rf -- allure-results allure-report playwright-report test-results blob-report .npm-cache .home node_modules'
                            }
                        }
                    }
                }
            }
        }
    }
}
