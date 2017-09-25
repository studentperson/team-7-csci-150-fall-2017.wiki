# Utility Functions - Utils.js

## Including Utils.js

To use functions in content scripts, include utils.js in the manifest along with the main .js to inject.

Example (In manifest.json):

    "content_scripts": [
        {
            "matches": ["https://mail.google.com/mail/*"],
            "js": ["scripts/host_gmail.js", "scripts/utils.js"]
        }
     ],
***

## Functions

### getParentOfClass(node, mclass)

Returns: The first node up from **node** which has class equal to **mclass**.  Returns null if none exists.

### getChildOfClass(node, mclass)

Returns: The first node down from **node** which has class equal to **mclass**.  Returns null if none exists