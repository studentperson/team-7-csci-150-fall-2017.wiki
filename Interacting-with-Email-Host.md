# Interacting with Email Host
The procedure for requesting information from and sending information to an email host's page is independent of the specific host.  All host-specific implementation is handled by the content script and is obfuscated from the main extension code.

## Retrieving message information

### Making a request via a context menu item
To request message information from the host page, use chrome.tabs.executeScript() as follows:

    chrome.tabs.executeScript({code: "context_retrieveMessage()"});

(More information on chrome.tabs: https://developer.chrome.com/extensions/tabs)

### Handling the response
The content script will send a response message back to the main extension.  The response object will take the following form:

    {type:"get_message", ID:"", recipients:["", ""], subject:"", messageBody:""}

**type: "get_message"** String: Indicates that this object contains information on email messages

**ID: ""** String: The unique ID identifying this message

**recipients: ["", ""]** Array of Strings: All intended recipients of this message

**subject: ""** String: The subject of the message

**messageBody: ""** String: The body of the message

***

The response should be handled using **chrome.runtime.onMessage.addListener(function(request, sender, sendResponse){})**

(More information on chrome.runtime: https://developer.chrome.com/apps/runtime)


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

Message information will be sent to the page in the same object format as it was received.

    {type:"get_message", ID:"", recipients:["", ""], subject:"", messageBody:""}

**type: "post_message"** String: Indicates that this object contains information to post to a message

**ID: ""** String: The unique ID identifying this message

**recipients: ["", ""]** Array of Strings: All intended recipients of this message

**subject: ""** String: The subject of the message

**messageBody: ""** String: The body of the message

Use chrome.tabs.query() to retrieve the active tab in the current window.  The callback function takes one argument: An array containing tabs which match the query.  Use index 0 to get the tab.

Use chrome.tabs.sendMessage(tabID, message) to send the message to the tab:

    chrome.tabs.query({active:true, currentWindow:true}, function(tabs)
    {
        chrome.tabs.sendMessage(tabs[0].id, {type:"post_message", ID:"", recipients:["",""], subject:"", messageBody:""});
    });

# Getting the message body (For Keyserver verification)
From the background page, call getEmail()

    getEmail().then(function(data)
    {
        //data is a string representing the message body
    });