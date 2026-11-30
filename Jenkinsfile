pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                // your build commands here
            }
        }
    }
    post {
        success {
            archiveArtifacts artifacts: 'dist/**', followSymlinks: false
        }
    }
}
