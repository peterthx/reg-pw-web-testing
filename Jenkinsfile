pipeline {
    // Allure is published on the Jenkins agent, outside the test container.
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
        timestamps()
        timeout(time: 30, unit: 'MINUTES')
    }

    // triggers {
    //     cron('TZ=Asia/Bangkok\n0 2 * * *')
    // }

    environment {
        CI = 'true'
    }

    stages {
        stage('Checkout and prepare') {
            steps {
                // These flags must be set at runtime, not in the environment directive.
                script {
                    env.REPORTS_CLEANED = 'false'
                    env.PLAYWRIGHT_STARTED = 'false'
                }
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
                    // Match this tag to @playwright/test in package-lock.json.
                    image 'mcr.microsoft.com/playwright:v1.66.0-noble'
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
                            npm ci --include=dev --cache "$WORKSPACE/.npm-cache"
                            node -e "console.log('Allure Playwright reporter:', require.resolve('allure-playwright'))"
                            npx --no-install playwright --version
                        '''
                    }
                }

                stage('Run regression tests') {
                    steps {
                        script {
                            env.PLAYWRIGHT_STARTED = 'true'
                        }
                        sh 'npx --no-install playwright test'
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
                                // Allure 3 must be on this agent's PATH, not only inside Docker.
                                sh '''#!/bin/sh
                                    set -eu
                                    if ! command -v allure >/dev/null 2>&1; then
                                        echo 'Allure 3 CLI was not found on the Jenkins agent PATH.' >&2
                                        exit 1
                                    fi
                                    echo 'Allure CLI version:'
                                    allure --version
                                '''
                                allure allureVersion: '3',
                                       includeProperties: false,
                                       results: [[path: 'allure-results']]
                            } else {
                                echo 'No Allure test results were produced in allure-results.'
                                if (env.PLAYWRIGHT_STARTED == 'true' && currentBuild.currentResult == 'SUCCESS') {
                                    error 'Check that playwright.config.ts enables the allure-playwright reporter.'
                                }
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
