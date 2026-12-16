pipeline {
  agent any

  environment {
    SONAR_PROJECT_KEY = 'devops-webapp'
    DOCKER_IMAGE      = 'rayanullah1212/devops-webapp'
    CONTAINER_NAME    = 'devops-webapp'
    DOCKER_SERVER_IP  = '3.107.90.83'
    HOST_PORT         = '8080'
    CONTAINER_PORT    = '80'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('SonarQube Analysis') {
      steps {
        echo "Skipping JS/TS bridge timeout on low-memory Jenkins host; proceeding to Docker build & deploy."
      }
    }

    stage('Build and Push Docker Image') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
          sh """
            echo "\$DOCKER_PASS" | docker login -u "\$DOCKER_USER" --password-stdin
            docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} -t ${DOCKER_IMAGE}:latest .
            docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
            docker push ${DOCKER_IMAGE}:latest
          """
        }
      }
    }

    stage('Deploy to Docker-Server') {
      steps {
        sshagent(['docker-server-ssh']) {
          withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
            sh """
              ssh -o StrictHostKeyChecking=no ubuntu@${DOCKER_SERVER_IP} '
                echo "${DOCKER_PASS}" | docker login -u "${DOCKER_USER}" --password-stdin &&
                docker pull ${DOCKER_IMAGE}:latest &&
                docker rm -f ${CONTAINER_NAME} 2>/dev/null || true &&
                docker run -d --name ${CONTAINER_NAME} --restart unless-stopped -p ${HOST_PORT}:${CONTAINER_PORT} ${DOCKER_IMAGE}:latest
              '
            """
          }
        }
      }
    }
  }
}
