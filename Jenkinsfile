pipeline{
agent any
stages{
stage('compile')
{
sh 'javac Helloworld.java'
}
}
stage('Run'){
steps{
sh 'java Helloworld'
}
}
}
}
