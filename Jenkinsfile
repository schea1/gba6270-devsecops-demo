pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Build stage running'
            }
        }

        stage('2. Unit Tests') {
            steps {
                sh '''
                    python3 -m venv venv
                    . venv/bin/activate
                    python -m pip install --upgrade pip
                    pip install -r requirements.txt
                    pip install pytest bandit
                    pytest test_app.py
                '''
            }
        }

        stage('3. SAST Security Scan (Bandit)') {
            steps {
                sh '''
                    . venv/bin/activate
                    bandit -r app.py -ll
                '''
            }
        }
    }

    post {
        success {
            archiveArtifacts artifacts: '**', followSymlinks: false, allowEmptyArchive: true
        }
    }
}
