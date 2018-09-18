### ``MASHUP Application``
### ``Team No:8``
### ``Name : Neeraj Padarthi(37)``
### ``Name : Pallavi Desai(63)``
### ``Lab Assignment: 1``
***

# Below is our application demo
https://youtu.be/QBnF4HdGxP8

# Objective

* The main objective of this application is that user will login into the page using login details either by registering or by social media sites like FaceBook and Gmail.
* Here this application has 4 features which are Maps Metadata Provider, Currency Conversion, Text to speech and Finding Recipes.
* Finally, application contains about page and contact page which gives the details of our project.

# FEATURES

* local storage is used to save the user login and password values.
* App id for FB login to activate.
* Used API for speech to text by converting the speech from the user.
* Used API for showing the Maps Metadata Provider it provides the details like city name, country ,latitude, longitude and its population of places by placing cursor or touch.
* Used API for currency conversion which converts the amount to the desired currency.
* Used API for finding the recipes by taking the input as the ingredients.
* Used API for text for speech for pronouncing the recipes.

# Registration Screen

* If the User is login in to the system for the first time then the user would be registering with the application.
* There are few mandatory columns where the user has to enter their details which are **First Name**,**Email ID**, **Password**,**Confirm Password**.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/RegisterPage.PNG)


# Registration Screen - Validations

* Numbers cannot be entered in First name.
* Email ID should be an valid one verified it by using **Regular Expression**.
* Password and Confirm Password should be same.
* Alphabets cannot be entered in Mobile number field and also it should be exactly 10characters in length.
* Below is the screenshot which includes the front-end validation.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/registerPageFrontEndValidation.PNG)

# Registration Screen - Code

* Used **onblur**,**onfocus** and **Keyup** methods for tab out and key In validation for the input fields.
* Once all the validation are true then we are setting the local storage and passing the control to the login page.
* Below are the screen shots which includes the validations and setting the local storage values.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/registrationPageValidations.PNG)

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/registrationPageSetting.PNG)

# Login Page Frontend

* User enters User name and password. Validation is done by the page.
* If any fields are empty or If user name and password did not match or any of fields proper error is thrown.
* If user has not signed in yet user can register by clicking link page.
* User can also login using Facebook and Google.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/Login%20Page.PNG)

# Login Page Validation

* Register page will store user name and password in local storage.
* When user clicks login button after entering credentials login page it will get key values pairs from local storage and compare it with user input. 
* If successful redirects to homepage otherwise error message will be thrown. 

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/Login_ValidationCode.PNG)

# Authentication using Oauth 2.0:

### Google Sign in :
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/GoogleLogin.PNG)

* First we obtain OAuth 2.0 credentials like client ID from the Google developer API Console. This client ID will be specified in meta date of our html page.
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/client_ID.PNG)

* Created sign with Google button with that already makes use of default settings.
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/google_Button.PNG)

* Then on click of button user details are fetched as shown in below JavaScript code and is redirected to homepage.
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/googleScript.PNG)

### Facebook Sign in :
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/facebookLogin.PNG)

* Visited Facebook developer account and created App ID which will be used in below JavaScript code
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/clietid_facebbok.PNG)

* JavaScript in my HTML that will asynchronously load the SDK into my pages. The async load means that it does not block loading other elements of your page.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/SDK_Facebook.PNG)

# Home Page Front-end

* When the user is directed to this page, user would be seeing the information about the mash up application.
* Towards the left side all the main functionality is listed in a section wise.
* Once when the section is clicked, functionality page would be appeared.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/homePage.PNG)

# Maps Metadata - Front End

* This application has 2 sections, one section has the map and other section would display the data corresponding to its location.
* This application provides the details like city name, country code , latitude, longitude and its population of places by placing cursor or touch.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/metdatainfo.PNG)

# Maps Metadata - Logic

* Implemented this logic using the H-maps functionality accessing with APP ID and APP code.
* Initially we will be communicating with the application through the APP ID and APP code.
* We need to set up the pixel ratio and initialize the map.
* Adding events to the map to make it interactive.
* Now we need to add the metadata layer to the maps.
* Capturing the events and updating the information in the text field

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/metadatainfocode.PNG)

# Currency Conversion - FrontEnd

* User would be providing the necessary details for converting the amount which are From Country, TO Country and Amount.        
* Once clicking on the convert then the converted amount would populate in the text box just below the submit button.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/currencyConversion.PNG)

# Currency Conversion - Logic

* Implemented this logic using a paid API from the fixer website.
* The input data which are From Country, TO Country and Amount are retrieved to refer in this section.
* The input data is used as the parameters which gets append to an API. HTTP Request is done for fetching the data.
* The API is used to fetch the converted amount. Basically the data in the API is defined in the Json content.
* Parasing is required for getting the required data.Once the parsing of data is done then the data is pushed into an array in a customized format.
* Now the data is pushed into a $scope variable for referring it in the view part.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/currencyConversionCode.PNG)


# Speech to text Module

* User will press start recognition button.
* User start speaking and module will display everything said by user.
* Module detects multiple voices.
* User can pause recognition. 

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/speech%20to%20text.PNG)

# Finding Recipes- FrontEnd

* This application will display all the top receipes and spell it for you by taking the ingredient as the parameter.
* Once clicking on the Find Button a new section would be displayed containing the top list recipe on one side and pronunciation of the result on the other side.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/recipe1.PNG)

# Finding Recipes- Logic

* Implemented this logic using an API from food2fork website and IBM Watson.
* The input data which is Ingredient are retrieved to refer in this section.
* The input data is used as the parameters which gets append to an API. HTTP Request is done for fetching the data.
* The API is used to fetch the top seven best recipes based on the user ratings. Basically the data in the API is defined in the Json content.
* Parasing is required for getting the required data. Once the parsing of data is done then the data is pushed into an array in a customized format.
* Now the data is pushed into a $scope variable for referring it in the view part.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/recipeCode.PNG)

# Class diagram for school library system

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/SchoolLibrarySystem.png)

# lint report

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/lint.PNG)

# Burndown chart for 1st increment

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/increment1.PNG)  

# Burndown chart for 2nd increment

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/increment2.PNG)

# Burndown chart for 3rd increment

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/increment3.PNG)

# Issues created for this project

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/issues.PNG)    

# Contributions

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/Documents/contribution.PNG)
