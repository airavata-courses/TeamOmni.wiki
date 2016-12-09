
### Amazon EC2
1. Create t2.large Ubuntu 14.04 EC2 Instance.
2. Tag the instance with appropriate identifier. 

### Install the following requirements on he EC2 Instance using the linked scripts-
1. [AWS CLI](https://raw.githubusercontent.com/airavata-courses/TeamOmni/master/scripts/requirements/AwsCliInstall.sh)  
2. [Amazon CodeDeploy Agent](https://raw.githubusercontent.com/airavata-courses/TeamOmni/master/scripts/requirements/AwsCodeDeployInstall.sh)  
3. [Docker](https://raw.githubusercontent.com/airavata-courses/TeamOmni/master/scripts/requirements/DockerInstall.sh)  

### AWS CodeDeploy
1. Create new Application and Deployment Group in AWS CodeDeploy.
2. Link it to the created EC2 instance.

### Travis Config
1. Update the .travis.yml with the created Application & Deployment Group information.
2. Commit and push the changes to Github.

## Architecture

![Milestone 2](https://github.com/airavata-courses/TeamOmni/blob/master/Milestone%20Architectures/Milestone2.png)

##Running the CI/CD flow  

* Following are the release branches which need to be built for the respective components: <br />
 - UI : [milestone2-orchestrationengine](https://github.com/airavata-courses/TeamOmni/tree/milestone2-orchestrationengine)
 - Orchestration Engine : [milestone2-orchestrationengine](https://github.com/airavata-courses/TeamOmni/tree/milestone2-orchestrationengine) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone2-orchestrationengine)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice B - Data Ingestor : [milestone2-microservice-B](https://github.com/airavata-courses/TeamOmni/tree/milestone2-microservice-B) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone2-microservice-B)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice C - Storm Detection : [milestone2-microservice-C](https://github.com/airavata-courses/TeamOmni/tree/milestone2-microservice-C) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone2-microservice-C)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice D - Storm Clustering : [milestone2-microservice-D](https://github.com/airavata-courses/TeamOmni/tree/milestone2-microservice-D) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone2-microservice-D)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice E - Forecast Trigger : [milestone2-microservice-E](https://github.com/airavata-courses/TeamOmni/tree/milestone2-microservice-E) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone2-microservice-E)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice F - Run Weather Forecast : [milestone2-microservice-F](https://github.com/Ameya05/TeamOmni/tree/milestone2-microservice-F) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone2-microservice-F)](https://travis-ci.org/airavata-courses/TeamOmni)