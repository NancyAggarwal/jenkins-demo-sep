pipeline{
    
    agent any
    tools{
        maven 'mymaven'
    }
    stages{
        stage('clone code'){
            steps{
                git 'https://github.com/Sonal0409/DevOpsCodeDemo.git'
            }
        }
        stage ('Code review'){
            steps{
                sh 'mvn pmd:pmd'
            }
        }
        stage ('compile'){
           steps{
               sh 'mvn compile'
           } 
        }
        stage('test code'){
            steps{
                sh 'mvn test'
            }
        }
        stage('package'){
            steps{
                sh 'mvn package'
            }
        }
    }
}
