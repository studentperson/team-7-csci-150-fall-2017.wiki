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
<img src="https://lh5.googleusercontent.com/fFgjKPUaRdbRMw3jMcYRdnWaothpFomqWQkleE01VtHOeIy7qcPVoI1fjqOyr4e6C5xIafKKm-2U4LI=w1366-h613"/>
<br>
<br>
Figure 1: Block Diagram
</div>

## Product perspective

The software consists of two major components: The Chrome extension and the keyserver.  The Chrome extension is downloaded from the Chrome Web Store onto the user's machine.  The keyserver is set up prior to product launch and will be accessible to all users of the application.

Most software functionality will be implemented on the user's machine within the Chrome extension's JavaScript files.

## Product functions

## User characteristics

## Constraints

## Assumptions and dependencies

## Apportioning of requirements


# Specific requirements


# Prioritization and release plan
