pipeline {
  agent any
  tools { maven 'M3' }
  options { timestamps() }

  stages {
    stage('Checkout') {
      steps {
        git url: 'https://github.com/leo0370/demo-app.git', branch: 'main'
      }
    }

    stage('Análisis / Tests') {
      steps {
        dir('demo-app') {
          bat 'mvn -v'
          bat 'mvn -B -DskipTests=false test'
        }
      }
      post {
        always {
          junit 'demo-app/target/surefire-reports/*.xml'
        }
      }
    }

    stage('Build / Package') {
      steps {
        dir('demo-app') {
          bat 'mvn -B -DskipTests clean package'
        }
      }
      post {
        success {
          archiveArtifacts artifacts: 'demo-app/target/*.jar', fingerprint: true
        }
      }
    }

    stage('Deployment local') {
      steps {
        bat '''
        if not exist C:\\deploy\\demo-app\\%BUILD_NUMBER% mkdir C:\\deploy\\demo-app\\%BUILD_NUMBER%
        copy /Y demo-app\\target\\*.jar C:\\deploy\\demo-app\\%BUILD_NUMBER%\\
        '''
        echo "Artefacto copiado a C:\\deploy\\demo-app\\%BUILD_NUMBER%"
      }
    }
  }
}
