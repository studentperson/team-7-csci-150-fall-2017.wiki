# Keyserver Module Definition

## uploadPublicKey(email:String, key:String)
email:String - The email to associate to this key

key:String - The ASCII armored version of the public key

## getPublicKey(email:String, keyserver:String) : String
email:String - The email whose key should be retrieved

keyserver:String - 'http://192.241.239.122:8888'

## checkEmailAvailable(email:String, keyserver:String) : Boolean
email:String - The email which should be checked

keyserver:String - 'http://192.241.239.122:8888'

## verifyKey(armoredMessage:String, privateKey:String) : Boolean
armoredMessage:String - The content of the verification email

privateKey:String - ASCII-Armored form of the private key

Decrypt the verification email, extract and verify link