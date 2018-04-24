Iteration3

### Our First Objective
Receive large amount of users search data from twitter/fb/amazon and filter for the user's interests. If possible use webservises provided by third party to get user interests. Using this information, we will post an add on user facebook profile according to user's interest. If user search item is laptop, then we will post a laptop add on his profile. Now there is high probability that user might click the add as it is of his/her particular interest. Its an AR add. Lets say user is interested in buying stydy table, then the add will show how it looks upon installation at particular place.

### Improvise objective
The user should be able to scan the surrounding using his phone or laptop camera. If user finds laptop or phone then our application will detect it and send display its accessories. Then user can click on the accessories and navigate to respective ecommerce page for purchase.

### Final Objective

With the improvised objective, now user should also be getting recommended suggestions based on his accessories list.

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

### Similar Recommended products

This api we have used to find the similar products
http://webservices.amazon.com/onca/xml?
Service=AWSECommerceService&
AWSAccessKeyId=[AWS Access Key ID]&
AssociateTag=[Associate ID]&
Operation=SimilarityLookup&ItemId=ASIN1,ASIN2,ASIN3&
SimilarityType=Random
&Timestamp=2018-04-23T22:12:44Z]
We have to provide the AWSAccessKeyId, AssociateTag and list of ItemIds for which we are searching similar items. 
The same api is used to search for the recommended items for both phone and laptop. Just we have to change the item ids.


### Architechture Diagram

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/arch_2.png)

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/arch3.PNG)

### Sequence Diagram

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/seq_2.png)

# Zenhub report:

### Issues of increment-3

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/zenhub%20pictures/inc-1.PNG)


![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/zenhub%20pictures/inc-2.PNG)


![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/zenhub%20pictures/inc-3.PNG)


### Burndown chart for the above issues

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/zenhub%20pictures/inc-4.PNG)


![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/zenhub%20pictures/inc-5.PNG)








## Implementation Status report.

### Work completed:

1. Activated links on 3D objects for Laptop

2.Activated Links on 3D objects for phone.

3.Explore Webservices for recomended objects.

4.Read accessories cost and display.

5.Create account to use webservices.

6.Display recomended items for the accessories of laptop

7.Display recomended items for  the accessories of phone.

8.Document the entire flow and missing gaps

9.Integrate and test functionalities related to both phone and laptop.

10.Document the project setup instructions.

11.Host project on sever and test from android phone.


### Description : 
The work has equally shared between all the four memebers of the team for the completion of increment-3.

### Resposnsibilites ,contribution and time allocated among team memebers.


1.MD USMAN GANI SYED (LabId: 3-1) - 25% of  work with 25 hours

He did the following tasks of iteration-3

a.Activated Links on 3D objects for phone.

b.Integrate and test functionalities related to both phone and laptop.

c.Explore Webservices for recomended objects.

2. MADHUKAR REDDY VURADI (LabId: 3-1) - 25% of work with 25 hrs

a.Activated links on 3D objects for Laptop


b.Create account to use webservices.


c.Document the project setup instructions.

3.CHAITANYA SAILESH TONDEPU (LabId: 3-2) - 25% of work with 25 hrs

a.Display recomended items for  the accessories of phone.



b.Host project on sever and test from android phone.


c.Read accessories cost and display.

4. SAI KRISHNA TEJA KUNISETTY (LabId: 3-2) - 25% of work with 25 hrs.


a.Display recomended items for  the accessories of Laptop.



b.Host project on sever and test from android phone.


c.Document the entire flow and missing gaps







