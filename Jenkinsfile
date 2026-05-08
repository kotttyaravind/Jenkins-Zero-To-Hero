pipeline
{
    agent {
  label 'test'
}
    stages{
        stage('build')
        {
            steps{
                echo "This is build stage"
                }

        }

        stage('test')
        {
            steps{
                sh 'mvn clean package'
            }
            post {
            success {
                   archiveArtifacts artifacts: '**/*.log'
                 }
                }

        }

        stage ('deploy')
        {
            steps{
                echo "This is deploy stage"
            }
        }
    }
}
