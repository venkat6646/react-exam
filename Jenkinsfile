pipeline{
    agent any
    stages{
        stage('build docker image')
        {
            steps{
                sh 'docker build -t venkat664/react-app:v1 .'
            }
        }
        stage('push image to docker hub')
        {
            steps{
                sh'echo venkat1438 | docker login -u venkat664 --password-stdin'
                sh 'docker push venkat664/react-app:v1 ' 

            }
        }
    }
}