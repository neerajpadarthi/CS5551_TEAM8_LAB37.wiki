![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/names.PNG)

## Video Demo

https://youtu.be/GJ1Zl4JAuNQ

# Objective

* The main objective of this application is that user will login into the page using login details by registering.
* User will enter places he/she wants to know about and get details about those places.
* User will be able to update profile details.
* User will be able to see search details and will be able to delete search history.
* User will be able to contact developers of page by sending email.
* User will get to know about page and developers through about us page.
* User will be able to logout of system.

# Features

* mongodb is used to store user details.
* Knowledge graph API is used to get details.
* Profile details and search history are updated using CRUD operation in MongoDB
* NodeMailer node module is used for sending emails.
* gmail API key and access keys are used for contact page.


## Registration Page

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/register.PNG)

User shall be able to register using register page. It has first name , last name, user name, password and security question fields.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/register1.PNG)

Mandatory fields if left empty error message is prompted. Also if password and confirm password does not match then error is is thrown. If user already exists , it will be warned.

## Registration Page Code

* Numbers cannot be entered in First name.
* Email ID should be an valid one verified it by using **Regular Expression**.
* Password and Confirm Password should be same.
* Alphabets cannot be entered in Mobile number field and also it should be exactly 10characters in length.
* Below is the screenshot which includes the front-end validation.
* Used **onblur**,**onfocus** and **Keyup** methods for tab out and key In validation for the input fields.
* Once all the validation are true then we are inserting in the MongoDB.
* Below are the screen shots which includes the validations and **Insert** operation into the DB.

 ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/registerhtml.PNG)
 ![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/registerdb.PNG)


## Login Page

User shall be able to login using user name and password.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/Login.PNG)

If username and password do not match , error will be displayed. Also if user name and password fields are empty error will be prompted.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/login1.PNG)


## Login Page Code

* Register page will store user name and password in MongoDB.
* When user clicks login button after entering credentials login page it will get key values pairs from DB and compare it with user input. 
* If successful redirects to homepage otherwise error message will be thrown. 
* Below are the screen shots which includes the validations and **Select** operation into the DB.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/loginhtml.PNG)
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/logindb.PNG)

## Home Page

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/homepage.PNG)

User can get to know the details of the place he/she wants to travel by entering in the destination fields and clicking enter.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/homepage1.PNG)


## Home Page Code

* This page contains search functionality and MongoDB insertion
* Once search operation is performed the result would be displayed and also the search criteria will be inserted into DB
* Below are Home page code screenshots which implements the above functionality.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/home.PNG)  
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/searchhtml.PNG)
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/insertd0.PNG)

## Profile Page

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/profile1.PNG)

Profile details of the user , which user user had entered during registration is stored in mongoDB. They are fetched from mongoDB and are displayed in this page. User will be able to update mobile number by pressing update button provided in the bottom

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/profile.PNG)

## Profile Page Code

* It fetches the data from DB for the particular login user.
* It also contains the update functionality where the user can update the mobile number.
* Once updated it would store the data in the DB
* Below are code screenshots

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/profilehtml.PNG) 
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/profileapps.PNG)
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/getDB.PNG)

## Search History Page

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/history1.PNG)

Search history of user will be stored in mongoDB which will be fetched and displayed in this page. User will be able to delete the search history using delete all button provided. 

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/history.PNG)


## Search History Code

* This page fetches the the data for the searched result from the DB.
* It also includes delete function, where it deletes all the history which is searched by the user
* Below are code screenshot for this functionality.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/historyhtml.PNG)
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/deleteapps.PNG)
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/deletedb.PNG)


## Contact Page

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37)

User can be able to send their queries using this page. There are fields like name and email ID to be entered and their message. 

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/contact1.PNG)

## Contact Page Code

* In google API console page , we enabled Gmail API and then created clientId, clientSecret, refreshToken and accessToken. And which are passed to module.
* Email ID , Name , Subject and Message are taken as input in html page and these fields are accessed in JS using scope in controller. These fields are sent to server using http get function.
* To email,from emails, subject and message which are entered by the user are set and is being send totransporter.sendMail funtion.
* Mail will be successfully sent and user will be prompted with the message.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/nodeangular.PNG)

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/nodeser1.PNG)

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/nodeser2.PNG)

## About Page

Details of developers of these pages are displayed in About Page

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/about.PNG)


## Burndown chart for 1st increment

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/inc1.PNG)

## Burndown chart for 2nd increment

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/inc2.PNG)

## Burndown chart for 3rd increment

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/inc3.PNG)

## Issues created for project

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab2/documnet/issues.PNG)

## Contribution Chart

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/contribution.PNG)

# References

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Lab3/Document/refer.PNG)


 