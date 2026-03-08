pipeline {
    agent any

    tools {
        maven 'Maven3'
    }

    parameters {
        string(name: 'BRANCH', defaultValue: 'master', description: 'Branch to build')
    }

    stages {
        stage('Validate branch') {
            steps {
                script {
                    def branches = sh(script: "git ls-remote --heads https://github.com/jenkins-docs/simple-java-maven-app.git | awk '{print \$2}' | sed 's|refs/heads/||'", returnStdout: true).trim().split("\n")
                    if (!branches.contains(params.BRANCH)) {
                        error "Branch ${params.BRANCH} does not exist. Available: ${branches}"
                    }
                }
            }
        }

        stage('Print branch') {
            steps {
                echo "Compiling branch: ${params.BRANCH}"
            }
        }

        stage('Check workspace') {
            steps {
                sh '''
                if [ -d "simple-java-maven-app" ]; then
                    echo "Project exists. Deleting..."
                    rm -rf simple-java-maven-app
                else
                    echo "Project does not exist"
                fi
                '''
            }
        }

        stage('Clone repository') {
            steps {
                git branch: "${params.BRANCH}", url: 'https://github.com/jenkins-docs/simple-java-maven-app.git'
            }
        }

        stage('Build with Maven') {
            steps {
                sh 'mvn -B -DskipTests clean package'
            }
        }
    }
}