node('built-in')
{
 stage('Contineous download')
{
   //For downloading or pulling the code from github
   git branch: 'main', url: 'https://github.com/sysgeeks4u/Maven-Tomcat.git'
}
stage('Contineous Build')
{
   //For build a execuatable applicatrion help of Maven
   sh 'mvn package'
}
stage('Contineous delivery')
{
//For deploy the build to a testing server
 deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'admin_qaserver', path: '', url: 'http://172.31.1.168:8080')], contextPath: 'testsam', war: '**/*.war'
}
stage('Contineous Test')
{
 //For downloading testing jar files
 git branch: 'main', url: 'https://github.com/sysgeeks4u/Functional-Testing.git'
 //To run testing.jar files
 sh 'jave -jar /var/lib/jenkins/workspace/Scripted-Pipeline/testing.jar'

}
stage('contineous deploy to production server')
{
//for deploying on prod server
deploy adapters: [tomcat9(alternativeDeploymentContext: '', credentialsId: 'admin_prodserver', path: '', url: 'http://172.31.3.62:8080')], contextPath: 'prodsam', war: '**/*.war'
}

}
