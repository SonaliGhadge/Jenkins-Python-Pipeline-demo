pipeline
{
    agent any

environment
    {
        // Define environment variables here
        VENV_PATH = '_venv'
        PYTHONPATH = '.'
    }

    stages
    {
        stage('Fetch Code')
        {
            steps
            {
                echo 'Fetching code...'
                // Add code fetching steps here
                git 'https://github.com/SonaliGhadge/Jenkins-Python-Pipeline-demo.git'
            }
        }
        

        stage('Setup Environment')
        {
            steps
            {
                echo 'Setting up environment...'
                // Add environment setup steps here
                sh '''
                python3 -m venv $VENV_PATH
                . $VENV_PATH/bin/activate
                pip install --upgrade pip
                pip install -r requirements.txt
                '''
            }
        }
        
        stage('Review Code')
        {
            steps
            {
                sh '''
                  . $VENV_PATH/bin/activate
                  flake8 app.py tests/
                  '''
            
            
            
        }
        
        }
        
          stage('Run Tests') {
            steps {
                sh '''
                    . ${VENV_PATH}/bin/activate
                    pytest tests --junitxml=reports/test-results.xml --cov=app --cov-report=xml
                '''
            }
        }
        
        stage('Archive Reports') {
            steps {
                junit 'reports/test-results.xml'
                archiveArtifacts artifacts: '**/coverage.xml', allowEmptyArchive: true
            }
        }
    
    }
}
