**WEB LAB 2**
***
1.Create an application which will display the desired videos based on the keywords entered by the user in the search tab (Hint: You tube API)
***
**Defining Problem:** The problem was to create an application that would search and display youtube videos using the youtube api.

**End Outputs:** The designs are all responsive Search Youtube Bar:
<br>
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/U-1.png) 
<br>
***

<br><br><br>
In order to observe an output,we have to give an input say Jabardasth for example:<br><br>
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/U-2.png)

<br><br>Playing a video from output:<br><br>
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/U-3.png)

<br><br>
**Step by Step Explanation:**<br><br>
**Step 1:**<br>
Home.html:A search bar is set with a header for the title and applied bootstrap/css to make the website responsive. I displayed the video by using ng-repeat to run through a list of html code created with the angularjs.
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/step1-1.PNG)
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/step1-2.PNG)
<br><br>
**Step 2:**<br>
After that I set up the angular js app, and controller,created a basic erase function that clears the search bar after the search button was selected which gives the function to get the youtube videos, which started out getting the input given in the search bar. After the text is taken the function starts out by making sure that the search bar isn’t empty before running function to avoid useless searches.
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/step%202.PNG)
<br><br>
**Step 3:**<br>
In the next step,i focused on initializing the handle variable in order to access the youtube api with the search string concatenated with the end of the API link in order to search for the videos.
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/step3.PNG)
<br><br>
**Step 4:**<br>
Passing the data obtained from the API with a error handler if there was an error accessing the API. If access was successful then I go through the length of data the was returned, if the video is not undefined then I would push the html code and the concatenated youtube link with the video id in order to display the video on the webpage.
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/step%204.PNG)
<br><br>

***
2.Develop a Tic-Tac-Toe game with Angular JS
Steps:1. Define an empty board (3*3) [It can be any m*m, but minimum 3*3]<br>
      2. Create 2 players [It can be any no of players but minimum 2]<br>
      3. Create recursive method to fill the blocks until any of the players wins the game<br>

**Defining Problem:** The problem was to create a web based tie tac toe using the AngularJS and displaying the winner or draw by this program. 

**End Outputs:** The designs are all responsive in the game sheet:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/1-game.png)

***
<br><br><br>
In order to observe an output,such as Player who selected 'X' as winner for example:<br><br>

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/1-final.png)
<br><br>
In order to observe an output,such as draw or tie between both then we observe:<br><br>

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/Screenshot%20(21).png)

<br><br>
**Step by Step Explanation:**<br><br>
**Step 1:**<br>
We make the user free to select the Gird which he want to play in then, when the user enters select game the games is started 
![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/1-gird%20code.png)

<br>
the drop down for the gird is created with the code:

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/1-gird%20formation.png)

**step 2:**
We make the result of match to be displayed and also we count the total matches winning numbers of each player which is  calculated till a program is run again.

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/Screenshot%20(15).png)

**step 3:**
The output is obtained by increasing the girds and also the total number of winning is observed here. 

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/1-gird.png)

Finally the sum of the winning numbers of player is displayed at end in the form of alert.

![](https://github.com/Kamaltejveerapaneni/Web-Cloud-Mobile-Lab/blob/master/Lab%20Assignment-2/Documentation/1-final.png )

 


