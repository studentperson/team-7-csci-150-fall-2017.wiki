- [Introduction](#introduction)
  - [Purpose](#purpose)
  - [Scope](#scope)
  - [Definitions, acronyms, and abbreviations](#definitions-acronyms-and-abbreviations)
- [Overall description](#overall-description)
  - [Product perspective](#product-descriptions)
  - [Product functions](#product-functions)
  - [User characteristics](#user-characteristics)
  - [Constraints](#constraints)
  - [Assumptions and dependencies](#assumptions-and-dependencies)
  - [Apportioning of requirements](#apportioning-of-requirements)
- [Specific requirements](#specific-requirements)
- [Prioritization and release plan](#prioritization-and-release-plain)

# Introduction

## Purpose

## Scope
"Cryptoid Mail" is a Chrome extension which provides email encryption functionality.  Features include public/private keypair generation, uploading public keys to a keyserver, automatic lookup of public keys for email recipients, and automatic message encryption/decryption.

The software will require a JavaScript code base with an implementation of OpenPGP encryption.  Private keys must be stored on the user's local machine, which will require access to the local disk.  In addition, a keyserver must be in place to accept public key uploads and lookups.  User authentication can be achieved on the local machine, by encrypting the on-disk private key with a passphrase.  The passphrase itself does not need to be stored on disk.

## Definitions, acronyms, and abbreviations
User: A person who interacts with the Chrome extension
Keyserver: A server which accepts public key uploads and key lookup queries
OpenPGP: An open-source email encryption standard
OpenPGPJS: A JavaScript implementation of OpenPGP
DESC: Description
RAT: Rationale
DEP: Dependency

# Overall description
<div style="float:right;">
<img src="https://lh4.googleusercontent.com/85WcTiimpVD4mV-YH-X6SGo-DZYC5Np9nBquiVRH4PZSnsr9TcAakozkrP4mE_40m2ziNSF8uiN6z0w=w1366-h613"/>
<br>
<br>
Figure 1: Block Diagram
</div>

## Product perspective

The software consists of two major components: The Chrome extension and the keyserver.  The Chrome extension is downloaded from the Chrome Web Store onto the user's machine.  The keyserver is set up prior to product launch and will be accessible to all users of the application.

Most software functionality will be implemented on the user's machine within the Chrome extension's JavaScript files.

## Product functions

# Registration
Users should be able to create an account using an email address and password.  A keypair will be automatically generated and the public key will be automatically uploaded.  The user will receive a verification email.  After verification the key will be publicly accessible.

# Login
Users should be able to login to their account using their email and password.  While logged in, emails can be automatically encrypted.

# Logout
Users should be able to logout of their account.  While logged out, their private key is protected behind a password encryption.

## User characteristics

## Constraints

## Assumptions and dependencies

## Apportioning of requirements

Andrew Robertson (Lead): User account functionality, email host communication, code consolidation

Andrew Bell: User interface, Popup HTML and Popup JavaScript

Yuvraj Singh: Context menu items and session storage

Cole Burrell: Keyserver implementation/communication, email verification

Norman Mamani: Encryption, decryption, key generation

# Specific requirements

**User Class 1 – The New User**

**Functional Requirement 1.1**

ID: NU_download

Title: Download Application

Desc: The Application should be available as a free download from the Chrome Web Store.  Google provides developers with 
the ability to distribute applications via its storefront.

RAT: For the user to download the application

DEP: None

**Functional Requirement 1.2**

ID: NU_regLocal

Title: Registering on the local machine

Desc: New users should be able to register an account on the local machine.  The username must take the form of a valid email address.  Setting a password is optional.  The password will be used to encrypt the generated private key which is stored on the user’s machine, the password will not be stored on any machine. 

RAT: To allow the user to associate generated keys with some email

DEP: NU_download

**Functional Requirement 1.3**

ID: NU_genKeys

Title: Generating the public/private keypair

Desc: After registering an email address and optional password with the local machine, a public/private keypair will be generated.  This requirement only refers to key generation, not registration or storage of the keys.

RAT: To generate a public/private keypair for the user

DEP: NU_download, NU_regLocal

**Functional Requirement 1.4**

ID: NU_storePrivate

Desc: After generation of the keypair, the application should store the private key in persistent memory on the user’s machine, with encryption with passphrase, if the user specified a passphrase

RAT: To save the user’s private key to the local machine

DEP: NU_download, NU_regLocal, NU_genKeys

**Functional Requirement 1.5**

ID: NU_regPublic

Desc: After saving the private key (the private key should be successfully saved first, to avoid registering a public key which has a lost/corrupted private key.  Generation of a new keypair is easy.  Pulling down a registered public key is near impossible), the public key should be sent to the key server to be registered with the user’s email.  Verification is handled later.

RAT: To register the user’s public key with the keyserver

DEP: NU_download, NU_regLocal, NU_genKeys, NU_storePrivate

**Functional Requirement 1.6**

ID: NU_verPublic

Desc: When the user uploads the public key to the keyserver, the server should send an email to the associated address with a verification link.  The public key is invalid until verified.

RAT: To verify the public key sent to the server belongs to the email address specified

DEP: NU_download, NU_regLocal, NU_genKeys, NU_storePrivate, NU_regPublic

**User Class 2 – Returning User**

**Functional Requirement 2.1**

ID: RE_login

Desc: Allows a user who has already registered to log in to their account and retrieve the private key which is stored on the local machine

RAT: To retrieve and decrypt the private key stored in local memory

DEP: NU_*

**Functional Requirement 2.2**

ID: RE_getPublic

Desc: Gets the pubic key from the keyserver for the recipient or sender of an email

RAT: To get the public key from the keyserver

DEP: NU_*

**User Class 3 - The Sender**

**Functional Requirement 3.1**

ID: SE_getOutgoing

Desc: Gets the outgoing message text from the email host page

RAT: To retrieve the outgoing message text

DEP: NU_*

**Functional Requirement 3.2**

ID: SE_encryptMessage

Desc: Encrypts an outgoing message

RAT: To apply the public key of recipient to encrypt the message

**User Class 4 - The Recipient**

**Functional Requirement 4.1**

ID: RP_getIncoming

Desc: Gets the text of an incoming message

RAT: To get the text from an incoming message in the user's inbox

**Functional Requirement 4.2**

ID: RP_decryptMessage

Desc: Decrypts an incoming message

RAT: To apply the recipient's private key to decrypt an incoming message

# Prioritization and release plan
