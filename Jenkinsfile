pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 45, unit: 'MINUTES')
    }

    tools {
        jdk 'jdk17'
        nodejs 'node16'
    }

    environment {
        SCANNER_HOME = tool 'sonar-scanner'
        // Pin the upstream source so a moving branch cannot silently change the build.
        UPSTREAM_COMMIT = '0dd1f875ad06bcc25b780458fab12de3dc69e36c'
    }

    stages {
        stage('Clean workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout reviewed source') {
            steps {
                git branch: 'main', url: 'https://github.com/Aj7Ay/Netflix-clone.git'
                sh 'git checkout --detach "$UPSTREAM_COMMIT"'
            }
        }

        stage('SonarQube analysis') {
            steps {
                withSonarQubeEnv('sonar-server') {
                    sh '''$SCANNER_HOME/bin/sonar-scanner \
                        -Dsonar.projectName=Netflix \
                        -Dsonar.projectKey=Netflix'''
                }
            }
        }

        stage('Quality gate') {
            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true, credentialsId: 'Sonar-token'
                }
            }
        }

        stage('Install dependencies') {
            steps {
                sh 'yarn install --frozen-lockfile'
            }
        }

        stage('OWASP dependency scan') {
            steps {
                dependencyCheck(
                    additionalArguments: '--scan ./ --disableYarnAudit --disableNodeAudit --failOnCVSS 7',
                    odcInstallation: 'DP-Check'
                )
                dependencyCheckPublisher pattern: '**/dependency-check-report.xml'
            }
        }

        stage('Trivy filesystem scan') {
            steps {
                sh 'trivy fs --exit-code 1 --severity HIGH,CRITICAL . > trivyfs.txt'
            }
        }

        stage('Docker build') {
            steps {
                // This key is a browser-visible TMDB API key, not a private server credential.
                // Scope it to this stage so package lifecycle scripts never receive it.
                withCredentials([string(credentialsId: 'TMDB_API_KEY', variable: 'TMDB_V3_API_KEY')]) {
                    sh 'docker build --build-arg TMDB_V3_API_KEY="$TMDB_V3_API_KEY" -t netflix:ci .'
                }
            }
        }

        stage('Trivy image scan') {
            steps {
                sh 'trivy image --exit-code 1 --severity HIGH,CRITICAL netflix:ci > trivyimage.txt'
            }
        }

        stage('Docker push') {
            steps {
                script {
                    withDockerRegistry(credentialsId: 'docker', toolName: 'docker') {
                        sh '''
                            docker tag netflix:ci sujeetv/netflix:${BUILD_NUMBER}
                            docker tag netflix:ci sujeetv/netflix:latest
                            docker push sujeetv/netflix:${BUILD_NUMBER}
                            docker push sujeetv/netflix:latest
                        '''
                    }
                }
            }
        }

        stage('Deploy to container') {
            steps {
                sh '''
                    docker rm -f netflix || true
                    docker run -d --restart unless-stopped --name netflix \
                        -p 8081:80 sujeetv/netflix:${BUILD_NUMBER}
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                dir('Kubernetes') {
                    sh '''
                        sed -i "s|image: .*|image: sujeetv/netflix:${BUILD_NUMBER}|" deployment.yml
                    '''
                    withKubeConfig(
                        credentialsId: 'k8s',
                        restrictKubeConfigAccess: true
                    ) {
                        sh 'kubectl apply -f deployment.yml'
                        sh 'kubectl apply -f service.yml'
                    }
                }
            }
        }
    }

    post {
        always {
            emailext(
                attachLog: true,
                subject: "${currentBuild.result}",
                body: "Project: ${env.JOB_NAME}<br/>" +
                    "Build Number: ${env.BUILD_NUMBER}<br/>" +
                    "URL: ${env.BUILD_URL}<br/>",
                to: 'sujeetv@gmail.com',
                attachmentsPattern: 'trivyfs.txt,trivyimage.txt'
            )
        }
    }
}
