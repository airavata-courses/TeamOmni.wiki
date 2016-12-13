
###Overview
In this milestone, Microservice F i.e. StormForecast service submits asynchronous jobs on a Mesos cluster. For communicating with this Mesos cluster, we use an Apache Aurora Thrift client. 
The user is able to monitor the progress of his job request simultaneously.

###User Interface: Job Submission & Resubmission

### Working: Connecting to Mesos Cluster and sending a Response
Once a job request is received from the user, The mesos service is executed and returns an EventOutput. Changes are made on the database to reflect the current status

