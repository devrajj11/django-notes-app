@Library("Shared") _
pipeline{
    agent { label 'test' }
    stages{
        stage('Hello'){
            steps{
                script{
                    hello()
                }
            }
        }
        stage('Code'){
            steps{
                script{
                    clone("https://github.com/devrajj11/django-notes-app.git","main")
                }
            }
        }
        stage('Build'){
            steps{
                script{
                    docker_build("notes-app","latest","devrajj12")
                }
            }
        }
        stage('Test'){
            steps{
                echo "Testing code"
            }
        }
        stage('Push to DockerHub'){
            steps{
                script{
                    docker_push("app", "latest", "devrajj12")
                }
            }
        }
        stage('Deploy'){
            steps{
                script{
                    docker_compose()
                }
            }
        }
    }
}
