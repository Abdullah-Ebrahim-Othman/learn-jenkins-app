pipeline {
    agent any

    stages {
        stage('build') {
            agent{
                docker{
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh'''
                    ls -la
                    node --version
                    npm --version
                    npm ci
                    npm run build
                    ls -la
                '''
            }
        }
        stage('Tests'){
            parallel{
                stage('unit test') {
                agent{
                    docker{
                        image 'node:18-alpine'
                        reuseNode true
                    }
                }
                steps {
                    sh'''
                        echo Test stage
                        test -f build/index.html
                        npm ci
                        npm test a
                        ls -la
                    '''
                }
                post {
                    always {
                        junit 'test-results/junit.xml'
                    }
                }
            }
            stage('E2E') {
                agent{
                    docker{
                        image 'mcr.microsoft.com/playwright:v1.64.1-noble'
                        reuseNode true
                    }
                }
                steps {
                    sh'''
                    npm install serve
                    node/modules/.bin/serve -s build &
                    sleep 10
                    npx playwright test --reporter=html
                    '''
                }
                post {
                    always {
                        
                    }
                }
            }
            }
        }
        
        stage('Deploy') {
            agent{
                docker{
                    image 'node:18-alpine'
                    reuseNode true
                }
            }
            steps {
                sh'''
                    npm install netlify-cli@20.1.1
                    node/modules/.bin/netlify --version
                '''
            }
        }
    }

}
