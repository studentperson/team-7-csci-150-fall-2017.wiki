# User Module Definition

## registerUser(email, pword)
Check email availability (Keyserver)

Generate keys (openpgp)

Save keys in localStorage

Upload public key (Keyserver)

Wait for verification

## loginUser(email, pword)
Load public key from localStorage

Load and decrypt private key from localStorage (openpgp)

## savePublic(key)
Saves the public key to localStorage

## savePrivate(key)
Saves the private key to localStorage