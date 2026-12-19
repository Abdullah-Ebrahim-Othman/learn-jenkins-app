pipeline {
    agent any

    environment{
        NETLIFY_SITE_ID = 'bf1e0475-7148-4643-9a12-54dacb1e1e63'
        NETLIFY_AUTH_TOKEN = credentials('netlify-token')
    }
    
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
         stage('Deploy Stagging') {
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
                    echo "Deploying to production. Site ID: $NETLIFY_SITE_ID"
                    node/modules/.bin/netlify --status
                    node/modules/.bin/netlify deploy --dir=build
                '''
            }
        }
        
        stage('Deploy Prod') {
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
                    echo "Deploying to production. Site ID: $NETLIFY_SITE_ID"
                    node/modules/.bin/netlify --status
                    node/modules/.bin/netlify deploy --dir=build --prod
                '''
            }
        }

        stage('Prod E2E') {
                agent{
                    docker{
                        image 'mcr.microsoft.com/playwright:v1.64.1-noble'
                        reuseNode true
                    }
                }
                environment{
                    CI_ENVIRONMENT_URL = ''
                }
                steps {
                    sh'''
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

}
