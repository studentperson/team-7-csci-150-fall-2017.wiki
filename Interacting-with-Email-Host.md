# Interacting with Email Host
The procedure for requesting information from and sending information to an email host's page is independent of the specific host.  All host-specific implementation is handled by the content script and is obfuscated from the main extension code.

## Retrieving message information

### Make the request
To request message information from the host page, use chrome.tabs.executeScript() as follows:

    chrome.tabs.executeScript({code: "getMessages()"});

(More information on chrome.tabs: https://developer.chrome.com/extensions/tabs)

### Handling the response
The content script will send a response message back to the main extension.  The response object will take the following form:

    {type:"get_message", messageBody:"", recipients:["", ""]}

**type: "get_message"** String: Indicates that this object contains information on email messages

**messageBody: ""** String: Contains the body of the message

**recipients: ["", ""]** Array of Strings: All intended recipients of this message

***

The response should be handled using **chrome.runtime.onMessage.addListener(function(request, sender, sendResponse){})**

(More information on chrome.runtime: https://developer.chrome.com/apps/runtime)

***

Example:

    chrome.runtime.onMessage.addListener(function(request, sender, sendResponse) {  
       if(request.type == "get_message") {  
          for(var i = 0; i < request.recipients.length; i++)  
          {  
             alert(request.recipients[i]);  
          }  
        
          alert(request.messageBody);  
       }  
    });

## Sending message information

