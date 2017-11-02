# Keyserver Module Definition

## uploadPublicKey(email:String, key:String)

## getPublicKey(email:String, keyserver:String) : String

## checkEmailAvailable(email:String, keyserver:String) : Boolean

## verifyKey(armoredMessage:String, privateKey:String) : Boolean
armoredMessage:String - The content of the verification email
privateKey:String - ASCII-Armored form of the private key

Decrypt the verification email, extract and verify link