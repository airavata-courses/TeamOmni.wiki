
### [Application Link](http://ec2-54-70-147-185.us-west-2.compute.amazonaws.com:8080/orchestrationengine/DiagnoseWeather.html)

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


##Running the CI/CD flow
* link to the original repo : https://github.com/airavata-courses/TeamOmni .<br /> link to forked repository: https://github.com/Ameya05/TeamOmni. 
* Following are the release branches which need to be built for the respective components: <br />
 - UI : [release-orchestrationengine](https://github.com/Ameya05/TeamOmni/tree/release-orchestrationengine)
 - Orchestration Engine : [release-orchestrationengine](https://github.com/Ameya05/TeamOmni/tree/release-orchestrationengine)
 - Microservice B - Data Ingestor : [release-microservice-B](https://github.com/Ameya05/TeamOmni/tree/release-microservice-B)
 - Microservice C - Storm Detection : [release-microservice-C](https://github.com/Ameya05/TeamOmni/tree/release-microservice-C)
 - Microservice D - Storm Clustering : [release-microservice-D](https://github.com/Ameya05/TeamOmni/tree/release-microservice-D)
 - Microservice E - Forecast Trigger : [release-microservice-E](https://github.com/Ameya05/TeamOmni/tree/release-microservice-E)
 - Microservice F - Run Weather Forecast : [release-microservice-F](https://github.com/Ameya05/TeamOmni/tree/release-microservice-F)

* Each feature & Release branch has its own version of .travis.yml file, thereby allowing each component to be built and deployed independently.

* Any code change (Push/Pull) to the release branch will invoke the CI/CD. 

* A dummy deploy.txt file can be made and pushed into the root for each of these branches to initiate the Travis CI/AWS Code Deploy. <br /> Travis CI will first build/test it and then upload the zipped file to [Amazon S3](https://console.aws.amazon.com/s3/home?region=us-west-2#&bucket=sga-team-omni&prefix=). <br /> Travis CI will later invoke the AWS Codedeploy for application SGA-TeamOmni which will deploy the apps to the EC2 Ubuntu instance.
 