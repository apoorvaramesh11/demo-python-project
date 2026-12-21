pipeline {
	agent any 

	environment {
		IMAGE_NAME = "apoorvar12/python-img"
		TAG = "${BUILD_NUMBER}" 
		FULL_IMAGE = "${IMAGE_NAME}:${TAG}"
	}

	stages {
	   stage("Cloning"){
		steps {
		   git branch: 'main', url: 'https://github.com/apoorvaramesh11/demo-python-project.git'
		    }
		}

	   stage("Build"){
		steps {
		   sh 'docker build -t  ${FULL_IMAGE} .'
		}	
	    }			

	   stage("Login to DockerHub") {
		steps {

		  withCredentials([
		  	usernamePassword(
			 credentialsId: 'DOCKERHUB_ID',
			 passwordVariable: 'DOCKER_PASS',
			 usernameVariable: 'DOCKER_USER'
		  )]) {
    			sh '''
				echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
			  '''
				}
	   		 }
		}

		stage("Push docker image") {
			steps {
				sh '''
				
					docker push ${FULL_IMAGE}
				'''				
			}
		}

		stage("Deploying to kubernetes") {
			steps {
				sh '''
					kubectl apply -f deployment.yaml
					kubectl apply -f service.yaml 
				'''
				}
			}
}
}
