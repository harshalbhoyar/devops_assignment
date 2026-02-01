pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 1, unit: 'HOURS')
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        DOCKER_REGISTRY = 'docker.io'
        COMPOSE_PROJECT_NAME = 'devops-assessment'
        APP_NAME = 'devops-assessment'
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Cloning repository...'
                checkout scm
            }
        }

        stage('Environment Setup') {
            steps {
                echo 'Setting up environment...'
                sh '''
                    if [ ! -f .env ]; then
                        cp .env.example .env
                        echo "Created .env from .env.example"
                    fi
                '''
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker images...'
                sh 'docker-compose build'
            }
        }

        stage('Start Services') {
            steps {
                echo 'Starting services...'
                sh 'docker-compose up -d'
                sleep(time: 10, unit: 'SECONDS')
            }
        }

        stage('Health Checks') {
            steps {
                echo 'Running health checks...'
                sh '''
                    echo "Checking backend health..."
                    docker-compose exec -T backend curl -f http://localhost:8000/admin || exit 1
                    
                    echo "Checking frontend health..."
                    docker-compose exec -T frontend curl -f http://localhost:5173 || exit 1
                    
                    echo "Checking nginx health..."
                    curl -f http://localhost:80 || exit 1
                '''
            }
        }

        stage('Backend Tests') {
            steps {
                echo 'Running backend tests...'
                sh '''
                    docker-compose exec -T backend python manage.py test core
                '''
            }
        }

        stage('Backend Linting') {
            steps {
                echo 'Running backend linting...'
                sh '''
                    docker-compose exec -T backend python -m flake8 . --max-line-length=100 --exclude=venv,migrations || true
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                echo 'Verifying deployment...'
                sh '''
                    echo "Backend API:"
                    curl -s http://localhost:8000/admin | head -20
                    
                    echo "\nFrontend:"
                    curl -s http://localhost:5173 | head -20
                    
                    echo "\nNginx proxy:"
                    curl -s http://localhost:80 | head -20
                '''
            }
        }

        stage('Cleanup') {
            when {
                failure()
            }
            steps {
                echo 'Stopping services due to failure...'
                sh 'docker-compose down -v'
            }
        }
    }

    post {
        always {
            echo 'Pipeline execution completed.'
            sh '''
                echo "=== Service Status ==="
                docker-compose ps || true
            '''
        }

        success {
            echo 'Pipeline succeeded! Application is running.'
            sh '''
                echo "Application is accessible at:"
                echo "  - Frontend: http://localhost"
                echo "  - Backend API: http://localhost/api"
                echo "  - Admin: http://localhost/admin"
            '''
        }

        failure {
            echo 'Pipeline failed!'
            sh '''
                echo "=== Logs ==="
                docker-compose logs --tail=50 || true
            '''
        }

        unstable {
            echo 'Pipeline is unstable!'
        }
    }
}
