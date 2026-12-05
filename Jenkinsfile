
pipeline {
    agent any

    stages {

        stage('Check Node') {
            steps {
                bat 'node --version'
                bat 'npm --version'
            }
        }

        stage('ECommerce POM Tests') {
            steps {
                dir('ECommerce_POM_Pattern/ECommerce_POM_Pattern') {
                    bat 'npm ci'
                    bat 'npx playwright install chromium firefox webkit'
                    bat 'npx playwright test'
                }
            }
        }

        stage('OrangeHRM POM Tests') {
            steps {
                dir('OHRM_PomSimpleDesign') {
                    bat 'npm ci'
                    bat 'npx playwright install chromium firefox webkit '
                    bat 'npx playwright test'
                }
            }
        }

        stage('SauceDemo POM Tests') {
            steps {
                dir('SauceDemko_PracticePOM') {
                    bat 'npm ci'
                    bat 'npx playwright install chromium firefox webkit'
                    bat 'npx playwright test'
                }
            }
        }
    }

    post {
        always {
            echo 'Jenkins Playwright pipeline execution completed.'
        }
    }
}
