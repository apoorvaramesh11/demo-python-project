pipeline {
	agent any 

	stages{
	   stage("Cloning"){
		steps {
		   git branch: 'main', url: 'https://github.com/apoorvaramesh11/demo-python-project.git'
		    }
		}

	   stage("Build"){
		steps {
		   sh 'docker build -t python-img .'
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
					docker tag python-img apoorvar12/python-img
					docker push apoorvar12/python-img
					'''				
			}
		}

		stage ("Run container") {
			steps {
				sh 'docker run -it -d --name cont-1 -p 5000:5000 python-img:latest'

			}
		}

}
}
