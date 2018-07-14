Mobile LAB 1 Professor : Yug Yung Lee

Team Id : 8

Team Member 1: Veerapaneni Kamal Tej 

Team Member 1 Mail Id: kv7g9@mail.umkc.edu

Team Member 1 Class Id : 21

Team Member 1 Contribution: Developed the Facebook API and created the login page page and done with the tet to speech.

***

Team Member 2 : Linga Sai Yuvesh Venketa Kotiala

Team Member 2 Mail Id: lkbqc@mail.umkc.edu

Team Member 2 Class Id : 10

Team Member 2 Contribution: Developed the program for analysing the word given by the text to speech in a negative or positive way to make the output percentage and used the guardian api for news and displayed the latest new according to the search.
***
YouTube Link:


***
1.
 Create an application which will display the login page which can be done by the desired login credentials or by facebook.

 Defining Problem: 
Main thing is to get internet permission in android studio: 

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/internet%20permission.PNG)

 Display Page: 

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/Screenshot_2018-07-13-20-09-33-217.jpeg)

 Code to analysis: 
 (i) Empty credentials
(ii) invalid credentials

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/username%20and%20password.PNG)

 (i) Empty credentials

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/Screenshot_2018-07-13-20-10-52-927.jpeg)


(ii) invalid credentials

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/Screenshot_2018-07-13-20-18-38-527.jpeg)

API for facebook:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/login%20code%20for%20python.PNG)

Login from facebook:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/from_FB.PNG)

Screen for Facebook password:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/Screenshot_2018-07-13-20-18-00-686.jpeg)

***

2.<br>
Speech to Text Recognition: 

**Defining Problem:**
Main thing is to get audio input permission in android studio because it is used as input for speech: 

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/record%20permission.PNG)

The final display of the text to speech:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/Screenshot_2018-07-13-20-29-09-796.jpeg)

 Later user will be directed to this page where user has to select the record icon seen below in order to recognize the speech that is to be given by the user after he selects the recording icon.
This feature is called as Speech to text recognition

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/speech%20to%20text%20code.PNG)

Here we check for device for text to speech:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/Screenshot_2018-07-13-20-29-13-559.jpeg)

Speech which was given by user will be shown in the text box at the top of the page

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/Screenshot_2018-07-13-21-35-01-247.jpeg)


3.
Sensitivity:
•	Positivity
•	Negativity
Now in order to know the sensitivity of the word that is either inputted as text or converted to text using speech to text converting method, we type the word and can observe the positivity and Negativity values associated with it.

Code for checking sensitivity:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/NEG%20or%20pos%20code.PNG)

Here we used uclassify api for classifying it into positive or negative speech as show below:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/n%20and%20pos%202.PNG)

The final output after analysis is given below:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/Screenshot_2018-07-13-20-28-59-277.jpeg)

4.
Get the latest news on a given topic using Guardian API:

The final picture of the news search is given:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/Screenshot_2018-07-13-20-12-12-615.jpeg)

The API for guardian news is:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/api%20for%20gradian%20c.PNG)

We passed a string to get the search topic and placed it in link for searching the desired topic:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/api%20for%20gradian%20serach.PNG)

We the output for the desired topics as given below:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/Screenshot_2018-07-13-20-12-23-223.jpeg)

when we press any link in the list below it is redirected to the guardian news website:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/MOBILE%20ASSIGNMENT%20LAB1/documentation/Screenshot_2018-07-13-20-12-31-611.jpeg) 
 