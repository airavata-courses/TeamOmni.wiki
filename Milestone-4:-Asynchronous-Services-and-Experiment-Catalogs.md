
##Overview  
The Microservice F delegates jobs onto the Mesos cluster. We have used Apache Thrift & Aurora for scheduling jobs on Mesos.  
The following components have been built for this milestone -  

 - Orchestration Engine : [milestone4-orchestrationengine](https://github.com/airavata-courses/TeamOmni/tree/milestone4-orchestrationengine) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone4-orchestrationengine)](https://travis-ci.org/airavata-courses/TeamOmni)  
 - Microservice F - Run Weather Forecast : [milestone4-microservice-F]
(https://github.com/airavata-courses/TeamOmni/tree/milestone4-microservice-F) [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=milestone4-microservice-F)](https://travis-ci.org/airavata-courses/TeamOmni)  


##UI  
The users can see a history of all the jobs submitted by clicking the **See Job History** button on the UI.
This has details of all jobs which that user has submitted. It also has a link to the output image of the job. 

##Design Questions and Answers  
- What are the job states on the Mesos cluster?  
PENDING | ASSIGNED | STARTING | RUNNING | FINISHED | FAILED

- How do you monitor jobs on the Mesos cluster?  
We submit the Mesos job in our Microservice F and then once it is created, we are using the Aurora ReadOnlyClient getTasksStatus api in Microservice F to fetch the status of the particular task. So in a way, the particular instance of Microservice is responsible for Creating and monitoring the Mesos job as well. 

- How do you reliably record state changes of the job progresses through the microservices?  
We poll Mesos every 10 seconds from the microservice to see if the job has either FINISHED, FAILED or got KILLED. Once we see that the Mesos job has ended, we write the result back to our Orchestration engine through the jersey EventOutput.

- What happens if the microservice that submits the job crashes? How do you recover?  
If a microservice crashes, the orchestration engine will receive an error. The Orchestration engine retries for a total of 3 times in case of any errors. So on the next retry, since the faulty microservice has crashed, the zookeeper node will know it and will route it to a healthy Microservice F instance
