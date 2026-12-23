pipeline {
    agent any
    
    options {
        disableConcurrentBuilds()

    }
    environment {
        IMAGE_NAME = "chdpraveen/multibranch-flask-app"
        GIT_USER = "chdpraveen"
        GIT_EMAIL = "durgapraveench10@gmail.com"
    }
    stages {
        stage('checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Push Image') {
            when { branch 'master'}
            steps {
                script {
                    env.IMAGE_TAG = "build-${BUILD_NUMBER}"

                    withCredentials([usernamePassword(
                        credentialsId: 'Dockercreds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'

                    )]) {
                        sh """
                        docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                        """
                    }
                }
            }
        }

        stage('update K8s manifest') {
            when { branch 'master'}
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'githubcreds',
                    usernameVariable: 'GIT_USERNAME',
                    passwordVariable: 'GIT_TOKEN'

                )]) {
                    sh """
                    git config user.name "$GIT_USER"
                    git config user.email "$GIT_EMAIL"
                    git fetch origin
                    git checkout master
                    git reset --hard origin/master
                    sed -i "s|image:.*|image: ${IMAGE_NAME}:${IMAGE_TAG}" k8s/deployment.yml
                    git add k8s/deployment.yml
                    git diff --cached --quiet || git commit -m "Updating image to ${IMAGE_TAG}"
                    git push https://${GIT_USERNAME}:${GIT_TOKEN}@github.com/chdpraveen/ProductionGradeCI_CD.git master
                    """
                }
            }
        }
    }
}
