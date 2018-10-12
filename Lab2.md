### ``Team No:8``
### ``Name : Neeraj Padarthi(37)``
### ``Name : Pallavi Desai(62)``
### ``Lab Assignment: 2``
***

# Below is our application demo

# Objective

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






