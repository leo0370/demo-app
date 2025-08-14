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

    // === Publicación en Artifactory (usando 8081) ===
    stage('Prepare Maven settings (Artifactory)') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'artifactory-creds',
                                         usernameVariable: 'ART_USER',
                                         passwordVariable: 'ART_PASS')]) {
          writeFile file: 'settings.xml', text: """
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0
                              https://maven.apache.org/xsd/settings-1.0.0.xsd">
  <servers>
    <server>
      <id>artifactory</id>
      <username>${ART_USER}</username>
      <password>${ART_PASS}</password>
    </server>
  </servers>
</settings>
"""
        }
      }
    }

    stage('Deploy to Artifactory (8081)') {
      steps {
        dir('demo-app') {
          // Usa 8081 que ya está arriba en tu máquina
          bat 'mvn -s ..\\settings.xml -B -DskipTests deploy -DaltDeploymentRepository=artifactory::default::http://localhost:8081/artifactory/libs-release-local'
        }
      }
    }
  }
}

