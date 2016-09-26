
Implementing mock services for a weather predictor using a microservice architecture.

##  Tools used:
* CI : Travis CI
* CD : AWS CodeDeploy (Application: SGA-TeamOmni)
* Storage : Amazon S3 

## Components:
* UI
* Orchestration Engine
* Microservice B : Data Ingestor
* Microservice C : Storm Detection
* Microservice D : Storm Clustering
* Microservice E : Forecast Trigger
* Microservice F : Run Weather Forecast

The service can be accessed through the following link:



### UI: <br />
 Portal where the user sends a request to access the service.

 Branch: feature-UI <br />
 Build : [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=feature-orchestrationengine)](https://travis-ci.org/airavata-courses/TeamOmni)<br />
 Technology: Angular.JS

### Orchestration Engine: <br />
 Workflow manager for the microservices. 

 Branch: feature-orchestrationengine <br />
 Build : [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=feature-orchestrationengine)](https://travis-ci.org/airavata-courses/TeamOmni)<br />
Language and Framework: Java8, Jersey

### Data Ingestor: <br />
 Accepts parameters from the user, generates and returns a URL to access the data file from Nexrad Level II archives.  <br />  
 Branch: feature-microservice-B <br />
 Build : [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=feature-microservice-B)](https://travis-ci.org/airavata-courses/TeamOmni)<br />
Language and Framework: Python2.7, Flask

### Storm Detection: <br />
Detects 3D storm and returns a .kml file.  

 Branch: feature-microservice-C <br />
 Build : [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=feature-microservice-C)](https://travis-ci.org/airavata-courses/TeamOmni)  <br />
Language and Framework: Java8, Jersey

### Storm Clustering: <br />
 Uses clustering-based algorithm to generate and return a clustering file.
 
 Branch: feature-microservice-D <br />
 Build : [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=feature-microservice-D)](https://travis-ci.org/airavata-courses/TeamOmni)  <br />
Language and Framework: Java8, Jersey

### Forecast Trigger: <br />
Returns a decision to run forecasts. 

 Branch: feature-microservice-E <br />
 Build : [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=feature-microservice-E)](https://travis-ci.org/airavata-courses/TeamOmni)  <br />
Language and Framework: Java8, Jersey

### Run Weather Forecast: <br />
Returns forecast outputs.
 
 Branch: feature-microservice-F  <br />
 Build : [![Build Status](https://api.travis-ci.org/airavata-courses/TeamOmni.svg?branch=feature-microservice-F)](https://travis-ci.org/airavata-courses/TeamOmni)  <br />
Language and Framework: Java8, Jersey