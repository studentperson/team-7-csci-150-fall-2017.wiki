# Encryption Module Definition

## generateKeypair(email, pword) : Object

Invokes openpgp to generate a keypair with preset parameters

Return Object: {pubkey:String, privkey:String}

pubkey and privkey are ASCII-armored versions of the generated keys

## encryptMessage(message, privkey, recipient) : String

Invokes the cache to retrieve the recipient's public key, if available. (Cache)

If not, invokes the keyserver to retrieve the recipient's public key. (Keyserver)

Invokes openpgp to encrypt a message using both the sender's private key and the recipient's public key. (openpgp)

Returns the encrypted message

## decryptMessage(message, privkey, sender) : String

Invokes the cache to retrieve the sender's public key, if available. (Cache)

If not, invokes the keyserver to retrieve the recipient's public key. (Keyserver)

Invokes openpgp to decrypt the message using both the user's private key and the sender's public key. (openpgp)

Returns: The decrypted message

## decryptPrivateKey(privkey, pword) : String

Decrypts the given private key block with the given password

Returns the ASCII armored version of the string