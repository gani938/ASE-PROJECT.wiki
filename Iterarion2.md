### Project Goal and Objectives

The user should be able to scan the surrounding using his phone or laptop camera. If user finds laptop or phone then our application will detect it and send display its accessories. Then user can click on the accessories and navigate to respective ecommerce page for purchase. 

### Specific Goal

### Zenhub issues
![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/zenhub%20pictures/ase-project.PNG)

### Zenhub closed issues
![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/zenhub%20pictures/ase-project%20issues%20closed.PNG)

### Zenhub burndown chart
![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/zenhub%20pictures/ase-project-burndown.PNG)

### Zenhub issuess after burndown
![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/zenhub%20pictures/ase-project%20issues.PNG)

Detect laptop or phone and Display their accessories.

##  Existing Services/REST API  Used
### PowerAI Vision

This IBM api/environment helps us apply deep learning to create trained models based on images that we upload and label. We train, deploy, and test a new object detection model. With this pattern, we use deep learning training to create a model for object detection. 
PowerAI Vision presents REST APIs for inference operations. We can use any REST client for object detection with our custom model, and can use PowerAI Vision UI to test it initially. In summary we do the following:
1.	Create a dataset for object detection with PowerAI Vision
2.	Train and deploy a model based on the dataset
3.	Invoke the model using REST calls

### Open SSL:

OpenSSL is a robust, commercial-grade, and full-featured toolkit for the Transport Layer Security (TLS) and Secure Sockets Layer (SSL) protocols. It is also a general-purpose cryptography library. We generate private/public key pair and SSL certificates using this library/tool. It is mandatory to have https for the web site so as to access it from chrome browser of android smart phones.

### AR.js

Efficient Augmented Reality for the Web is made possible through the AR.js javascript framework. This library/api is based on: 
i.	three.js -  3d on the web.
ii.	artoolkit! -  augmented reality

### Architechture Diagram

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/arch_2.png)

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/arch3.PNG)

### Sequence Diagram

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/seq_2.png)

## Testing

### Unit Testing

Every single application should be tested before the deployment to the server. Here, we will use Mocha as the test running framework, and Chai as the assertion library. User interface as well as functionality can be thoroughly tested. Media support detection, camera detection, multiple camera detection, image capture and upload, object detection, appropriate accessory display, navigation to ecommerce site are few of the subtasks that can be provided with unit tests.

###Example1: test.index.js
### sample code

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/test1.PNG)

###Example2: rendering-test.js
### sample code

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/test2.PNG)

### Implementation 

Device independent mobile friendly web application is developed using nodejs and related js frameworks.

### Deployed Application Screenshots

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/output2_1.png)

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/output2_2.png)

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/output2_3.png)

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/output2_4.png)

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/output2_5.png)

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/output2_6.png)


## Project Management: 

## Description 

### AI API

We chose the IBM PowerAI Vision API for object detection in our project as it gives us scope to experience the typical work flow of machine learning i.e preprocessing dataset, training, validation and predicting; 

We uploaded and captioned twenty pictures each of smartphones and laptops. We then trained the model and tested the prediction accuracy of the model.

### AR for Web

We used AR.js to build the initial code base necessary for presenting different accessories relative to the product. We used a couple of markers to indicate the two target objects needed to be detected. 

We were able to successfully place/overlay a 3d object (iphone case - mdl) when first marker is detected on screen and a laptop charger when second marker was used. 

### Object detection, 

We captured the frame from the camera and uploaded it to powerai vision api through nodejs site. We were able to receive the json output and parse it.


### Responsibility (Task, Person) 
	
![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/tasks.PNG)

### Contribution

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/contribution_itr2.PNG)


## Work to be completed 


### Description 

Accessory selection and ecommerce redirect We need to receive user input and redirect to the relevant ecommerce web page.

Integration We need to refactor and ensure work-flow 

### Testing & UI
We need to test and make cosmetic changes for better user experience. 





