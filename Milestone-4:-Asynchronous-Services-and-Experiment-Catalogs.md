
###Overview
In this milestone, Microservice F i.e. StormForecast service submits asynchronous jobs on a Mesos cluster. For communicating with this Mesos cluster, we use an Apache Aurora Thrift client. 
The user is able to monitor the progress of his job request simultaneously.

###User Interface: Job Submission & Resubmission

### Working: Connecting to Mesos Cluster and sending a Response
Once a job request is received from the user, The mesos service is executed and returns an EventOutput. Changes are made on the database to reflect the current status



###Design Questions and Answers
What are the job states on the Mesos cluster?
PENDING | ASSIGNED | STARTING | RUNNING | FINISHED | FAILED

How do you monitor jobs on the Mesos cluster?

How do you reliably record state changes of the job progresses through the microservices?


What happens if the microservice that submits the job crashes? How do you recover?
How do you model the metadata about a submission state and expose it to the user?
How do you manage user-selected resubmissions