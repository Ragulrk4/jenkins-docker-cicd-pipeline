pipeline {
  agent any
  triggers { pollSCM('H/2 * * * *') }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Build Image') { steps { sh 'docker build -t flask-cicd-app:${BUILD_NUMBER} .' } }
    stage('Test') {
      steps {
        sh 'docker rm -f test-app || true'
        sh 'docker run -d --name test-app flask-cicd-app:${BUILD_NUMBER}'
        sh 'sleep 8'
        sh 'docker exec test-app python -c "import urllib.request as u; print(u.urlopen(\'http://localhost:5000/health\').read())"'
      }
      post { always { sh 'docker rm -f test-app || true' } }
    }
    stage('Deploy') {
      steps {
        sh 'docker rm -f flask-app || true'
        sh 'docker run -d --name flask-app -p 5000:5000 flask-cicd-app:${BUILD_NUMBER}'
      }
    }
  }
}
