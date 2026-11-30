pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Build stage running'
                // Replace or add your real build commands below, e.g.:
                // sh 'ls -la'
            }
        }
    }
    post {
        success {
            archiveArtifacts artifacts: '**', followSymlinks: false, allowEmptyArchive: true
        }
    }
}
