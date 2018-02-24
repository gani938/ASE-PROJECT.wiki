## Iteration1 Release

### Services Used

For 3d view and Augemented Reality, we have used AR.js and A-Frame

We are exploring the IBM machine learning APIS for object detection. In our case objects are laptop and mobile. Currently we are exploring to train and develop the api. Once it is developed, will be integrated in the next release.



## Architechture Diagram

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/Architectural%20diagram.PNG)

## Testing

## Implementation


For the current iteration, we have partially developed our project goal. Its still under refinement. Lets go through the current implementation. We have developed a web application which will be hosted on a server. The client can access it from any browser either from laptop or phone and get the feel of our AR application. By developing a web application it becomes accessible to everyone instead of downloading and installing OS specific applications(like android/IOS). The user will open the application and scan objects using camera. If the scan results found any laptop/phone, then our application will recognize and show accessories for it. 

But, here we have not yet fully implemented the object detection. So instead of using actual phone, we are using "hiro marker" to scan. If our application found hiro marker, then it will display a 3d view oh a phone. So, basically on scanning hiro marker we are showing the 3d image of phone. This was our 1st step. Later we replace hiro marker with actual phone and 3d image of phone with its accessories. 

Technologies and Libraries Used:
NodeJs, AR.js, HTML,CSS,JS


## Deployment

Here we have used hiro marker to display 3d image of phone. Later this hiro marker will be replaced with physical phone. On scanning the physical phone, we display its accessories in 3d.
![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/phone.png)

Here we have used kanji marker to display 3d image of laptop. Later this kanji marker will be replaced with physical laptop. On scanning the physical laptop, we display its accessories in 3d.
![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/laptop.png)






