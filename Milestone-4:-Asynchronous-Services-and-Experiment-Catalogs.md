
###Overview
In this milestone, Microservice F i.e. StormForecast service submits asynchronous jobs on a Mesos cluster. For communicating with this Mesos cluster, we use an Apache Aurora Thrift client. 
The user is able to monitor the progress of his job request simultaneously.

###User Interface: Job Submission & Resubmission

### Working: Connecting to Mesos Cluster and sending a Response
Once a job request is received from the user, The mesos service is executed and returns an EventOutput. Changes are made on the database to reflect the current status



###Design Questions and Answers
- What are the job states on the Mesos cluster?  
PENDING | ASSIGNED | STARTING | RUNNING | FINISHED | FAILED

- How do you monitor jobs on the Mesos cluster?  
We submit the Mesos job in our Microservice F and then once it is created, we are using the Aurora ReadOnlyClient getTasksStatus api in Microservice F to fetch the status of the particular task. So in a way, the particular instance of Microservice is responsible for Creating and monitoring the Mesos job as well. 

- How do you reliably record state changes of the job progresses through the microservices?  
We poll Mesos every 10 seconds from the microservice to see if the job has either FINISHED, FAILED or got KILLED. Once we see that the Mesos job has ended, we write the result back to our Orchestration engine through the jersey EventOutput.

- What happens if the microservice that submits the job crashes? How do you recover?  
If a microservice crashes, the orchestration engine will receive an error. The Orchestration engine retries for a total of 3 times in case of any errors. So on the next retry, since the faulty microservice has crashed, the zookeeper node will know it and will route it to a healthy Microservice F instance
