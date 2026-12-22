pipeline {
    agent any
    triggers { pollSCM('H/2 * * * *') }
    environment { IMAGE_NAME = 'grefory/frontend' }
    stages {
        stage('Version') {
            steps {
                script {
                    env.BRANCH = (env.BRANCH_NAME ?: env.GIT_BRANCH.replaceFirst('origin/', ''))
                    env.IMAGE_TAG = env.BRANCH.replace('/', '-') + '-' + env.GIT_COMMIT
                }
            }
        }
        stage('Build image') {
            steps { sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .' }
        }
        stage('Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push $IMAGE_NAME:$IMAGE_TAG'
                    script {
                        if (env.BRANCH in ['main', 'release']) {
                            sh 'docker tag $IMAGE_NAME:$IMAGE_TAG $IMAGE_NAME:latest'
                            sh 'docker push $IMAGE_NAME:latest'
                        }
                    }
                }
            }
        }
        stage('Deploy') {
            when { expression { env.BRANCH in ['main', 'release'] } }
            steps { build job: 'infra-deploy', wait: false }
        }
    }
    post { always { deleteDir() } }
}
