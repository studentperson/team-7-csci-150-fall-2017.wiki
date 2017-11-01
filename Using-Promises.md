# Using Promises

## Setting up a Promise
If foo is an asynchronous function, it can be set up as a promise as follows:

    function foo(param)
    {
        return new Promise(resolve, reject)
        {
            //Do something asyncronous

            //Check for success
            if(success)
                resolve(result); //result is the return value
            else
                reject(reason); //reason is a message indicating why the process failed
         }
    }

## Calling a promise
The promise can be called as follows:

    foo(my_param).then(
        function(result)
        {
            //Resolve, handle successful case
        },
        function(reason)
        {
            //Reject, handle unsuccessful case
        }
    );