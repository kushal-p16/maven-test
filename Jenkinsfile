pipeline {
    agent any
    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }
    environment {
        DOCKER_REPO = 'kushalp1657/simple-calculator'
    }
    stages {
        stage('SCM Synchronization') {
            steps {
                echo 'Fetching source code from GitHub'
                checkout scm
            }
        }
        stage('Static Verification') {
            steps {
                echo 'Validating Maven project'
                bat 'mvn validate'
            }
        }
        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling and executing JUnit tests'
                bat 'mvn clean package'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
        stage('SonarQube Analysis') {
            steps {
                echo 'Starting SonarQube analysis'
                withSonarQubeEnv('SonarQube-Local') {
                    bat 'mvn sonar:sonar'
                }
            }
        }
        stage('Docker Image Build') {
            steps {
                echo 'Building Docker Image...'
                bat 'docker build -t %DOCKER_REPO%:%BUILD_NUMBER% .'
            }
        }
        stage('Docker Image Tag') {
            steps {
                echo 'Tagging Docker Image...'
                bat 'docker tag %DOCKER_REPO%:%BUILD_NUMBER% %DOCKER_REPO%:latest'
            }
        }
        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        @echo off
                        echo Logging in to Docker Hub...
                        "%SystemRoot%\\System32\\WindowsPowerShell\\v1.0\\powershell.exe" -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | docker login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"
                        if errorlevel 1 exit /b 1
                        echo.
                        echo Pushing build-number image...
                        docker push %DOCKER_REPO%:%BUILD_NUMBER%
                        if errorlevel 1 (
                            echo Build-number image push failed!
                            docker logout
                            exit /b 1
                        )
                        echo.
                        echo Pushing latest image...
                        docker push %DOCKER_REPO%:latest
                        if errorlevel 1 (
                            echo Latest image push failed!
                            docker logout
                            exit /b 1
                        )
                        echo.
                        echo Both images pushed successfully!
                        docker logout
                        exit /b 0
                    '''
                }
            }
        }
    }
    post {
        success {
            echo 'Build, SonarQube analysis, and Docker push completed!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
