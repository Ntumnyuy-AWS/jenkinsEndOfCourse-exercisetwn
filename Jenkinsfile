
pipeline {
    agent any

    tools {
        nodejs "node"
    }

    stages {
        stage('Diagnose Node Environment') {
            steps {
                sh '''
                    echo "=== NODE ENVIRONMENT ==="
                    echo "PATH=$PATH"
                    echo "Node location:"
                    which node
                    echo "NPM location:"
                    which npm
                    echo "Node version:"
                    node --version
                    echo "NPM version:"
                    npm --version
                    echo "Node shared libraries:"
                    ldd "$(which node)" | grep libatomic
                '''
            }
        }

        stage('increment version') {
            steps {
                script {
                    dir("app") {
                        sh "npm version minor --no-git-tag-version"

                        def packageJson = readJSON file: 'package.json'
                        def version = packageJson.version

                        env.IMAGE_NAME = "$version-$BUILD_NUMBER"
                    }
                }
            }
        }

        stage('Run tests') {
            steps {
                script {
                    dir("app") {
                        sh "npm install"
                        sh "npm run test"
                    }
                }
            }
        }

        stage('Build and Push docker image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'docker-credentials',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {
                    sh "docker build -t nsairun/myapp:${IMAGE_NAME} ."
                    sh 'echo $PASS | docker login -u $USER --password-stdin'
                    sh "docker push nsairun/myapp:${IMAGE_NAME}"
                }
            }
        }

        stage('commit version update') {
            steps {
                script {
                   withCredentials([gitUsernamePassword(
                      credentialsId: 'github-credentials',
                      gitToolName: 'Default'
                      )]) {
                   sh '''
                        git config user.email "jenkins@example.com"
                        git config user.name "jenkins"

                        git add app/package.json

                        git commit -m "ci: version bump" || echo "No changes to commit"

                        git push https://github.com/Ntumnyuy-AWS/jenkinsEndOfCourse-exercisetwn.git HEAD:main
                    '''
                  }
               }
            }
       }
    }
}
