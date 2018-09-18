
## Login Page:

* User enters User name and password. Validation is done by the page.
* If any fields are empty or If user name and password did not match or any of fields proper error is thrown.
* If user has not signed in yet user can register by clicking link page.
* User can also login using Facebook and Google.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/Login%20Page.PNG)

## Login Page Validation

* Register page will store user name and password in local storage.
* When user clicks login button after entering credentials login page it will get key values pairs from local storage and compare it with user input. 
* If successful redirects to homepage otherwise error message will be thrown. 

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/Login_ValidationCode.PNG)

## Authentication using Oauth 2.0:

### Google Sign in :
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/GoogleLogin.PNG)

First we obtain OAuth 2.0 credentials like client ID from the Google developer API Console. This client ID will be specified in meta date of our html page.
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/client_ID.PNG)

Created sign with Google button with that already makes use of default settings.
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/google_Button.PNG)

Then on click of button user details are fetched as shown in below JavaScript code and is redirected to homepage.
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/googleScript.PNG)

### Facebook Sign in :
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/facebookLogin.PNG)

Visited Facebook developer account and created App ID which will be used in below JavaScript code
![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/clietid_facebbok.PNG)

JavaScript in my HTML that will asynchronously load the SDK into my pages. The async load means that it does not block loading other elements of your page.

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/SDK_Facebook.PNG)

## Speech to text Module

Features:

* User will press start recognition button.
* User start speaking and module will display everything said by user.
* Module detects multiple voices.
* User can pause recognition. 

![](https://github.com/neerajpadarthi/CS5551_TEAM8_LAB37/blob/master/documents/speech%20to%20text.PNG)


