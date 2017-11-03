# User Module Definition

## registerUser(email, pword) : Boolean
Check email availability (Keyserver)

Generate keys (openpgp)

Save keys in localStorage

Upload public key (Keyserver)

Wait for verification

Returns: true if registration was successful, false if not

## loginUser(email, pword)
Load public key from localStorage

Load and decrypt private key from localStorage (openpgp)

Returns: true if login was successful, false if not

## savePublic(key)
Saves the public key to localStorage

## savePrivate(key)
Saves the private key to localStorage

## loadPage(pageID)
Loads page depending on the pageID that was passed (use the form id that is in the HTML)
if not logged in it will bring to the log in screen, if passed empty string it goes to the main menu