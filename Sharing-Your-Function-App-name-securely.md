In many cases, for the Azure Functions team to properly investigate an issue with a Function App, we need to know your Function App name. If you are fine sharing your site name publicly (e.g. `myfunctions.azurewebsites.net`), then you can just do that.

However, if you prefer not to share it publicly on the forum or in a Github issue (which we fully understand), there is an alternate way that will allow the team to know your site name without revealing it to others:
- In the portal manually run one of your functions
- In the log stream output the invocation will log a message like `2017-03-07T20:44:04.401 Function started (Id=561d7a18-2664-4807-b142-ee3738472667)
`
- Share this UTC time and Id value with us - they are enough for us to look up your details