## Iteration1 Release

### Services Used

For 3d view and Augemented Reality, we have used AR.js and A-Frame

We are exploring the IBM machine learning APIS for object detection. In our case objects are laptop and mobile. Currently we are exploring to train and develop the api. Once it is developed, will be integrated in the next release.



## Architechture Diagram

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/Architectural%20diagram.PNG)

## Testing

1. Input: scan hiro marker
   output: display phone in 3d
   status: passed
2. Input: scan kanji marker
   output: display laptop in 3d
   status: passed

## Implementation


For the current iteration, we have partially developed our project goal. Its still under refinement. Lets go through the current implementation. We have developed a web application which will be hosted on a server. The client can access it from any browser either from laptop or phone and get the feel of our AR application. By developing a web application it becomes accessible to everyone instead of downloading and installing OS specific applications(like android/IOS). The user will open the application and scan objects using camera. If the scan results found any laptop/phone, then our application will recognize and show accessories for it. 

But, here we have not yet fully implemented the object detection. So instead of using actual phone, we are using "hiro marker" to scan. If our application found hiro marker, then it will display a 3d view oh a phone. So, basically on scanning hiro marker we are showing the 3d image of phone. This was our 1st step. Later we replace hiro marker with actual phone and 3d image of phone with its accessories. 

Technologies and Libraries Used:
NodeJs, AR.js, HTML,CSS,JS


### Sample code:

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/itr1_code.PNG)


## Deployment

Here we have used hiro marker to display 3d image of phone. Later this hiro marker will be replaced with physical phone. On scanning the physical phone, we display its accessories in 3d.
![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/phone.png)

Here we have used kanji marker to display 3d image of laptop. Later this kanji marker will be replaced with physical laptop. On scanning the physical laptop, we display its accessories in 3d.
![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/laptop.png)

## Project Management

Implementation status report

User Stories:
 1. Explore and find best suitable technologies
 2. Create a sample AR application with 3d object cube
 3. Teach the learnings to team members 
 4. Develop a 3d objects for phone and laptop 
 5. Integrate 3d objects phone and laptop by replacing with cube 
 6. Explore IBM object detection machine learning APIS
 7. wiki Document-iteration
 8. Prepare presentation for release

Description:  Allocated the first iteration work equally to the team member. Everyone in the team has actively 
 participated and did 25% of the project work for the iteration 1 which mounts to successful completion of it. 
 Responsibility,Contribution and Time allocated.

 1. MD USMAN GANI SYED has did the first 3 sub tasks in the iteration one i.e

   1.   Explore and find best suitable technologies, 
   2.   Create a sample AR application with 3d object cube 
   3.   Teach the learnings to team members . The time allocated for contributing this sub tasks is 24hrs. 

 2. VURADI MADHUKAR REDDY has did two tasks 

   1.  Develop a 3d objects for phone and laptop
   2.  Prepare presentation for release. The time allocated for contributing this tasks is 20hrs

 3. KUNISETTY SAI KRISHNA TEJA  did a  task  Integrate 3d objects phone and laptop by replacing with cube. 
 He did the task for 16hrs.

 4. TONDEPU CHAITANYA SAILESH has did two tasks 

  1.   Explore IBM object detection machine learning apis. 
  2.   wiki Document-iteration-1(s) -8.

 He was allocated 16hrs for contributing this two tasks.

### zenhub screenshots

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/closed_tasks.PNG)

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/ir1_report.PNG)

![](https://github.com/gani938/ASE-PROJECT/blob/master/documentation/ir1_task_summary.PNG)



### Bibliography

 1.https://medium.com/arjs/augmented-reality-in-10-lines-of-html-4e193ea9fdbf
 2. https://code.tutsplus.com/tutorials/code-your-first-augmented-reality-app-with-arkit--cms-29705
 3. https://github.com/jeromeetienne/AR.js/blob/master/README.md
 4. https://aframe.io/blog/arjs/
 5. https://github.com/jeromeetienne/AR.js-docs
 6. https://www.omnivirt.com/blog/examples-effective-augmented-reality-ads/
 7. https://jeromeetienne.github.io/AR.js/





