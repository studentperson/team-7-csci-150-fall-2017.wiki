# Keyserver Function Definitions
All asynchronous functions herein should be implemented as promises.

## function checkEmailAvailable(email)

Inputs:
 email - String - The email address to check

Asynchronous: Yes

Resolve: function(available)
 Available - boolean - If this email is currently available

Reject: function(err)
 err - string - Error message indicating why the transaction failed

## function uploadPublicKey(email, key)

Inputs:
 email - String - The email address to assign the key for
 key - String - The ASCII armored form of the public key
  
Asynchronous: Yes

Resolve: function()

Reject: function(err)
 err - String - Error message indicating why the transaction failed

## function lookupKey(email, key)

Inputs:
 email - String - The email address to lookup the key for

Asynchronous: Yes

Resolve: function(key)

Reject: function(err)
  err - String - Error message indicating why the transaction failed