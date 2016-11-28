
### Amazon EC2
There are 3 Production EC2 instances in which our microservices get deployed.
 - Team Omni Production: 54.161.1.4
 - Team Omni DR1: 54.197.155.250
 - Team Omni DR2: 54.158.12.209

Each EC2 instance has 1 of each Microservice running on it.
i.e. 54.161.1.4 has one Microservice B, one Microservice C, one Microservice D, one Microservice E & one Microservice F running.

### Zookeeper server & API Gateway
The orchestration engine/API Gateway & Zookeeper server resides at 54.70.147.185. This EC2 instance is considered to be highly available.

### Deployment / Registration Strategy
The Deployment takes place one at a time on each EC2 instance. 
 - During the app start, the microservice registers itself in the Zookeeper server and creates a zNode with the details of its Endpoint i.e. IP, Port and Workload.
 - The API Gateway contacts the zookeeper server and fetches all registered instances of a particular microservice.
 - It then determines the one having lowest workload and then directly makes a call to the Endpoint.

##Running the CI/CD flow  

* Following are the release branches which need to be built for the respective components: <br />
 - UI : [milestone3-orchestrationengine](https://github.com/airavata-courses/TeamOmni/tree/milestone3-orchestrationengine)
 - Orchestration Engine : [milestone3-orchestrationengine](https://github.com/airavata-courses/TeamOmni/tree/milestone3-orchestrationengine) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone3-orchestrationengine)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice B - Data Ingestor : [milestone3-microservice-B](https://github.com/airavata-courses/TeamOmni/tree/milestone3-microservice-B) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone3-microservice-B)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice C - Storm Detection : [milestone3-microservice-C](https://github.com/airavata-courses/TeamOmni/tree/milestone3-microservice-C) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone3-microservice-C)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice D - Storm Clustering : [milestone3-microservice-D](https://github.com/airavata-courses/TeamOmni/tree/milestone3-microservice-D) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone3-microservice-D)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice E - Forecast Trigger : [milestone3-microservice-E](https://github.com/airavata-courses/TeamOmni/tree/milestone3-microservice-E) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone3-microservice-E)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice F - Run Weather Forecast : [milestone3-microservice-F](https://github.com/Ameya05/TeamOmni/tree/milestone3-microservice-F) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone3-microservice-F)](https://travis-ci.org/airavata-courses/TeamOmni)