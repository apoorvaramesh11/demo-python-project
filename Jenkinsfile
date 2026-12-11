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
		   sh 'docker rmi -f $(docker images -aq)'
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

		stage ("Run container") {
			steps {
				sh 'docker rm -f $(docker ps -aq)'
				sh 'docker run -it -d --name cont-1 -p 5000:5000 ${FULL_IMAGE}'

			}
		}

}
}
