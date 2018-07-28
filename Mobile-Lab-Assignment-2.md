Mobile LAB 1 Professor : Yug Yung Lee

Team Id : 8

Team Member 1: Veerapaneni Kamal Tej 

Team Member 1 Mail Id: kv7g9@mail.umkc.edu

Team Member 1 Class Id : 21


***

Team Member 2 : Linga Sai Yuvesh Venketa Kotiala

Team Member 2 Mail Id: lkbqc@mail.umkc.edu

Team Member 2 Class Id : 10

***
YouTube Link:
https://youtu.be/0u60zZ17Www 


***

**The Home screen Outcome of the App:**

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/home%20page.jpeg)
<br>



**Here in this Lab Assignment we are supposed to use a file storage as a storage of data**
 
<br>The file is stored in gallery on clicking the photo when take from Camera.

Code For getting the Photo from camera:
<br>
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/request%20for%20camera.PNG)

<br>
Code for saving the photo taken from the camera activity:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/photo%20from%20camera.PNG)

The button for Taking the photo access which is given a "on-click" function which leads to "TakePhoto" function in the Java file:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/from%20gallery%20page.jpeg)



**The other service which we used was getting the saved photo which was taken earlier:**

<br>
Code for getting the Photos from gallery:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/image%20from%20local%20storage.PNG)

Button for the access of photos from the gallery is given by the access of "onclick" function in java file:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/from%20gallery%20page.jpeg)

Selecting data from gallery:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/select%20image.jpeg)

**The next service which we used in this app is using a Machine Learning API** 

<br> Here we see that the photos which are taken from camera or from the gallery are used by the machine learning API "https://azure.microsoft.com/en-us/try/cognitive-services/" where we can get the features like Pose, Smile, Glasses, Gender and estimated age.

**Here we created the API key and Endpoint API for the service :** 
<br>
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/face%20recognition%20api%20key.PNG)

**The API key and Endpoint API for the service are saved in String.xml for future using the API credentials:**
<br>
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/api%20string%20code.PNG)

**The next thing which App does is fetching the connection with the server:**
<br>
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/1.PNG)

**The java async Task which is used to Update automatically with the App screen:**
<br>
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/api%20get%20data.PNG)

**The Put data to asyn function:**

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/output%20display.PNG)

**Getting Grid Layout:**

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/grid%20layout%20page.jpeg)

**After we select Photo from gallery it displays as:**

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/detect%20the%20image.jpeg)

we also defined a function for displaying the processing file: 

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/not%20a%20face%20detection.jpeg)

Face detection and displaying the output : 

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/detection%20op.jpeg)

Converting the data into emotions:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/emotion.PNG)

**We also designed the file to detect when there are no faces:**

Code:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/no%20face%20detected.PNG)

input:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/noa%20a%20face-1.jpeg)

Output:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/not%20a%20face-2.jpeg) 

**At the end we displayed all in the form of logs in Timestamps :**

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Mobile%20Lab%20Assignment%202/documentation/log%20page.jpeg)


 
 

