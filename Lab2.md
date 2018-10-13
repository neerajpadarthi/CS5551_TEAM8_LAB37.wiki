### ``Team No:8``
### ``Name : Neeraj Padarthi(37)``
### ``Name : Pallavi Desai(62)``
### ``Lab Assignment: 2``
***

# Below is our application demo

# Objective - Android

## Android

* The main objective of this application is that user will login into the page using login details by registering.
* This application does sentiment analysis using uclassify APIs.It gives us positive and negative sentiment of statement that is entered by user. 
* This application also does speech recognition.

# FEATURES

## Android

* Firebase is used for authentication and registering.
* Product id was used for firebase authentication.
* Used uclassify API for sentiment analysis.
* Read ID of uclassify is used for analysis.
* Used Mic phone hardware to analyze speech.

## Registration Page

* If user has no account for application first user will register.
* If user already has account user can cliclick on Sign in link given.
* User has to enter email id and password.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/Register3.PNG)

After successful registration we can see email and password is added to Firebase.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/FirebaseAdd.PNG)

## Registration Page Validation

Both email ID and password fields are mandatory and hence have to entered other wise error message will be displayed.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/Register2.PNG) 

## Registration Page Code

In oncreation method instance of firebaseauth class is created and is fetched by using .getinstace.  

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/registerCode2.PNG)

When user enters mail ID and Password in text filed and press Register button, Onclick method is invoked and the contents of method is seen in this below image. First we verify if username field and password field is not empty. If not empty createUserWithEmailAndPassword method of firebase instance is called and username password is sent to it.   

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/registerCode1.PNG)

In layout.xml file attributes of text field and button are set. Below code explains it.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/registerCode3.PNG)

In AndroidManifest.xml we need to obtain permission to get access of internet and to record audio. Internet to access firebase for registration.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/registerCode4.PNG)

After registration is successful ,we can see new user being added to users list in firebase web page. 

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/FirebaseAdd.PNG)


## Login Page

* If user successfully registered he/she will be redirected to this page.
* User can also click sign in link to get to this page.
* User has to enter user name and password and click on login button.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/login.PNG)

## Login Validation

* Both user name and password are mandatory fields.
* If not entered error meassagwe will be displayed.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/loginRegister.PNG)

## Login Code

In oncreation method instance of firebaseauth class is created and is fetched by using .getinstace.  

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/LoginCode2.PNG)

When user enters mail ID and Password in text filed and press sign in  button, Onclick method is invoked and the contents of method is seen in this below image. First we verify if username field and password field is not empty. If not empty signInWithEmailAndPassword method of firebase instance is called and username password is sent to it. 

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/LoginCode1.PNG)

In layout.xml file attributes of text field and button are set. Below code explains it.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/LoginCode3.PNG)

## Sentiment Analysis.

 Upon entry of statement by used application will give us negative and positive sentiment of the statement.

Scenario 1 : Input- "I am awesome "

             Output: Positive =0.95 and Negative = 0.41

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/Positive.PNG)

Scenario 2 : Input- "I am sad "

             Output: Positive =0.03 and Negative = 0.96

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/negative.PNG)

## Sentiment Analysis Code

We need to import okhttp libraries to make http call to send text and get back json value that has sentiment class attributes.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/homeImport.PNG)

API for sentimental analysis looks like this. It contains "address"+"Sentimental Classify"+ Read API Key + Text string.  

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/homeAPi.PNG)

In return from making a http API call we will get a json value which looks like below. It has 2 classes positive and negative which will tell the sentiment of statement.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/ResponseAPI.PNG)

After entering text in text field and Analyze button is clicked below method will be called.
It will get contents from text field and send it to API and and when result is returned in form of json, class values are stringified and displayed in text area.  

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/homemain.PNG)

## Hardware Used

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/Listening.PNG)

## Mic Code

We have to get permission if we need to record the video. In Andriod Manifest XML file we need to specify that as show below.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/Hardware1.PNG)

If the mic image on the screen is clicked below method will be invoked. New intent is declared with ACTION_RECOGNIZE_SPEECH activity. And if successful the obtained text will be printed into text field other wise throws error that "voice recognition is not supported".

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/Hardware2.PNG)

# IONIC Mashup

## IONIC - Objective

* The main objective of this application is to create a Mashup page that should have two web services and one Cordova plugin.

## IONIC - Features

* local storage is used to save the user login and password values.
* Used an API for finding the wiki details of the searched result.
* Used an API for finding the fun details about the number searched.
* Used a plugin for Barcode for finding the details about the product scanned.

## IONIC - Registration Screen

* If the User is login in to the system for the first time then the user would be registering with the application.
* There are few mandatory columns where the user has to enter their details which are User Name, Password, Confirm Password.

 ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/IMG_6151.jpg)

## Registration Screen - Validations

* Entered values in User Name, Password and Confirm Password should be of at least of three characters.

## Registration Screen - Code

* Once all the validation are true then we are setting the local storage and passing the control to the login page.
* Below are the screenshots which includes the validations and setting the local storage values.

 ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/register.PNG)

## Login Page 

* User enters Username and Password. Validation is done by the page.
* If any fields are empty or If Username and Password did not match or any of fields proper error is thrown.
* If user has not signed in yet user can register by clicking link page.     

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/IMG_6150.jpg)

## Login Page - Code

* Register page will store user name and password in local storage.
* When user clicks login button after entering credentials login page it will get key values pairs from local storage and compare it with user input.
* If successful redirects to homepage otherwise error message will be thrown.

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/index.PNG)

## Home Page 

* When the user is directed to this page, user would be seeing the information about the mash up application.
* This page includes a menu item including the API's and Plugin used in this App.

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/IMG_6152.jpg) 

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/IMG_6153.jpg) 
  
## Home Page - Code

* Information listed in the home page is defined here.
* When a particular menu is selected it routes to a new page 

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/playlists.PNG)

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/menu.PNG)

## Knowledge Search 

* User will be entering the value in the search box and click on submit.
* Once the value is entered, the entered value would be appended to the API and response is the Json Format which would be used to parse the required information.
* Once the values are fetched it would display it in the result section which would be only triggered once the submit button is clicked.

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/IMG_6154.jpg)

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/knowledge.PNG)

## Number Fun Search 

* This API is used to fetch the facts about the number searched by the user.
* The main operation is triggered only when the submit button is clicked.
* The input values are number and the typeof number which is data and math.
* If date is entered it would fetch details in date perspective and same with the math option which would produce in the math perspective. 
* Once the value is entered, the entered value would be appended to the API and response is the Json Format which would be used to parse the required information.
* Once the values are fetched it would display it in the result section which would be only triggered once the submit button is clicked.

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/IMG_6154.jpg) 
 
  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/search.PNG)


## Barcode Scanner

* Implemented this logic by installing the Cordova Barcode Plugin.
* By clicking on button it would scan the barcode via camera which is on a product and would display the product information.
* Each functionality has a separate controller.

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/IMG_6155.jpg) 

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/IMG_6156.jpg)

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/barcode.PNG)

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/controller.PNG) 

## Unit Test Cases

* This application would check whether the user entered fields contains a number or not. If the number is entered a validation would be fired which says numeric cannot be entered as well as test case would be failed.
* The above logic is implemented in Knowledge search and Number facts.

  ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/testcase.PNG)     


## Burndown chart for 1st increment

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/BurndownChart1.PNG)

## Burndown chart for 2nd increment

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/BurndownChart2.PNG)

## Burndown chart for 3rd increment

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/BurndownChart3.PNG)

## Issues created for project

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/issues.PNG)

## Contribution Chart

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/contribution.PNG)

# References

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/References.PNG)