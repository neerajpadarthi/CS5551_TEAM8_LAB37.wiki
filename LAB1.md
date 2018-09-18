### ``MASHUP Application``
### ``Team No:8``
### ``Name : Neeraj Padarthi(37)``
### ``Name : Pallavi Desai(63)``
### ``Lab Assignment: 1``
***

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





       



