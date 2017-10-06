# Registration Process
Each step here defines a description of the work to be performed, as well as any functions which will need to be invoked by another step.  Additional functions can be added as desired.

Public and private keys will be stored in background.js as the variables:

    var pubkey
    var privkey

The background page can be accessed from popup.js using:

    chrome.extension.getBackgroundPage();

The popup page and its elements can be accessed from background.js using:

    var popup = getPopup();
    popup.getElementById('someElement');

HTML Elements:

    Username: id="usrname" call using document.getElementById("usrname").value (to get string)
    Password: id="password" call using document.getElementById("password").value (to get string)
    

## Step 1
### Description:
A form should accept three inputs: email, password, and confirm password.  Popup.js will check to ensure the email is valid and that the passwords match.
### Functions:
popup.js : reg_throwError(message:String) - Displays an error message
### On Complete:
background.js : reg_checkEmailAvailable()


## Step 2
### Description:
Background.js will check if the email is available.  Get the email address and send a lookup query to the hkp server.  If the email is available, call step 3.  Otherwise, display an error using reg_throwError(message)
### Functions:
background.js : reg_checkEmailAvailable() - Starts the process of checking if an email is available.  Called by step 1
### On Complete:
background.js : reg_generateKeys() (Email available)
popup.js : reg_throwError() (Email unavailable)

## Step 3
### Description:
Background.js will generate a public/private keypair, then encrypt the private key with the password.  The private and public key will be stored on disk.  Store the keys using localStorage.setItem(name, value).

The names of the items to be stored are:

username + '_privkey'

username + '_pubkey'

### Functions:
background.js : reg_generateKeys() - Starts the process of key generation/storage.  Called by step 2 (and step 4 if test fails)
### On Complete:
background.js : reg_testKeys()

## Step 4
### Description:
Background.js will load the keys from disk, and decrypt the private key with the password.  It will encrypt a test phrase with the public key.  The private key will then be used to decrypt the test phrase.  If the test passes, call step 5, otherwise, call step 3, reg_generateKeys() to generate a new keypair (the previous pair was corrupted)
### Functions:
background.js : reg_testKeys() - Starts the process of testing keys.  Called by step 3
### On Complete:
background.js : reg_uploadPublic() (Success)

background.js : reg_generateKeys() (Failure)

## Step 5
### Description:
Background.js will send the public key to the server.  A verification email will be sent.  The user should be able to click a single button to automatically decrypt the link and open it (in a new tab), to verify.  After this the registration is complete.
### Functions:
background.js : reg_uploadPublic() - Uploads a public key to the key server.  Called by step 4
