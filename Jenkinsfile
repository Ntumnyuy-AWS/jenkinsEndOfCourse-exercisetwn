
@Library('jenkins-shared-library') _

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
                    ldd "$(which node)" | grep libatomic || true
                '''
            }
        }

        stage('increment version') {
            steps {
                incrementVersion()
            }
        }

        stage('Run tests') {
            steps {
                runTests()
            }
        }

        stage('Build and Push docker image') {
            steps {
                buildAndPushDockerImage()
            }
        }

        stage('commit version update') {
            steps {
                commitVersionUpdate()
            }
        }
    }
}
