
### [Application link](http://ec2-54-70-147-185.us-west-2.compute.amazonaws.com:8080/orchestrationengine/)

### Amazon EC2
There are 3 Production EC2 instances in which our microservices get deployed.
 - Team Omni Production: 54.158.13.195
 - Team Omni DR1: 54.84.20.235
 - Team Omni DR2: 54.174.28.219

Each EC2 instance has 1 of each Microservice running on it.
i.e. 54.161.1.4 has one Microservice B, one Microservice C, one Microservice D, one Microservice E & one Microservice F running.

### Architecture 
![](https://github.com/airavata-courses/TeamOmni/blob/master/Milestone%20Architectures/Milestone3.png)

### Zookeeper server & API Gateway
The orchestration engine/API Gateway & Zookeeper server resides at 54.70.147.185. This EC2 instance is considered to be highly available.

### Deployment / Registration Strategy
The Deployment takes place one at a time on each EC2 instance. 
 - During the app start, the microservice registers itself in the Zookeeper server and creates a zNode with the details of its Endpoint i.e. IP, Port and Workload.
 - The API Gateway contacts the zookeeper server and fetches all registered instances of a particular microservice.
 - It then determines the one having lowest workload and then directly makes a call to the Endpoint.

### Fault Tolerance
Fault Tolerance is implemented using Zookeeper. When the microservices start up, they register themselves in the zookeeper server by creating an ephemeral node. Once this is done, there is a session open between the microservice and zookeeper which keeps the node alive. If suppose there is any fault with the application and it shuts down, the session breaks and the ephemeral node is removed.
The Api gateway/ Orchestration engine always queries the Zookeeper server and looks at the nodes present for a certain microservice. This way, since if there is any fault with any microservice the node will no be present, the Orchestration engine will never be able to fetch a faulty microservice URL. Instead, it will only get the Healthy URLs.

### Service Discovery 
Whenever a Microservice starts up, it registers itself on the Zookeeper by creating an ephemeral node. To access a microservice, The orchestration engine queries the Zookeeper server and gets the nodes registered for that microservice. Later, the  orchestration engine hits the microservice instance having a minimal workload.

### Load Balancing
Each node on Zookeeper is associated with a workload value, which defines the current load on that service instance. Whenever a microservice receives a request, it updates(increments) the workload value for it's node on Zookeeper. Later, after the request is processed, it again updates(decrements) the workload value. Hence, whenever the orchestration engine queies Zookeeper, it receives the nodes for the requested service and hits the service instance having the minimum workload value at that point.


##Running the CI/CD flow  

* Following are the release branches which need to be built for the respective components: <br />
 - UI : [milestone3-orchestrationengine](https://github.com/airavata-courses/TeamOmni/tree/milestone3-orchestrationengine)
 - Orchestration Engine : [milestone3-orchestrationengine](https://github.com/airavata-courses/TeamOmni/tree/milestone3-orchestrationengine) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone3-orchestrationengine)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice B - Data Ingestor : [milestone3-microservice-B](https://github.com/airavata-courses/TeamOmni/tree/milestone3-microservice-B) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone3-microservice-B)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice C - Storm Detection : [milestone3-microservice-C](https://github.com/airavata-courses/TeamOmni/tree/milestone3-microservice-C) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone3-microservice-C)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice D - Storm Clustering : [milestone3-microservice-D](https://github.com/airavata-courses/TeamOmni/tree/milestone3-microservice-D) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone3-microservice-D)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice E - Forecast Trigger : [milestone3-microservice-E](https://github.com/airavata-courses/TeamOmni/tree/milestone3-microservice-E) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone3-microservice-E)](https://travis-ci.org/airavata-courses/TeamOmni)
 - Microservice F - Run Weather Forecast : [milestone3-microservice-F](https://github.com/airavata-courses/TeamOmni/tree/milestone3-microservice-F) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone3-microservice-F)](https://travis-ci.org/airavata-courses/TeamOmni)