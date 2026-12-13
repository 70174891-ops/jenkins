pipeline {
  agent any

  environment {
    SONAR_PROJECT_KEY = 'devops-webapp'
    DOCKER_IMAGE      = 'rayanullah1212/devops-webapp'
    CONTAINER_NAME    = 'devops-webapp'
    DOCKER_SERVER_IP  = '3.107.90.83'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('SonarQube Analysis') {
      steps {
        withSonarQubeEnv('sonarqube-server') {
          script {
            def scannerHome = tool 'sonar-scanner'
            sh """
              "${scannerHome}/bin/sonar-scanner" \
                -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                -Dsonar.sources=. \
                -Dsonar.javascript.exclusions=**/* \
                -Dsonar.typescript.exclusions=**/* \
                -Dsonar.css.exclusions=**/*
            """
          }
        }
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
                docker run -d --name ${CONTAINER_NAME} --restart unless-stopped -p 8081:80 ${DOCKER_IMAGE}:latest
              '
            """
          }
        }
      }
    }
  }
}