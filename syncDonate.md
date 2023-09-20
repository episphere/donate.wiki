## Purpose

EpiDonate web services are configured to enable user-governed data platforms. A typical application will have users manage their contributions through Web Applications. This page will focus on the mechanism to authorize and operate data exchanges entirely as in-browser processes coded as (client-side) JavaScript.

### Application Assembly

The Web Application, served from a URL, will pass parameters as attribute-value pairs either as search (preceded by a "?") or hash (preceded by "#") content. The distinction between the two is that changes in search will cause the application to reload, whereas hash content can be edited without triggering any execution. The application might then be served from a URL composed along this pattern:

```
https://someDomain.io/#donateToken=yourToken&donateUrl=deploymentUrl&someAttribute=someValue
```

### Parameter extraction using syncDonate.mjs

From within the application, the synchronization library can be imported as
```
sync = (await import('https://episphere.github.io/donate/syncDonate.mjs')).sync
``` 
which will harvest the user credentials ```donateUrl``` and URL of the target epiDonate deployment ```donateUrl```.
If the two parameters were provided in the URL hash, they will be captured and removed from their original location in the URL. This is the recommended option, which will protect that information from "prying eyes". However, if the desired behavior is to keep the parameters visible, all it takes is to provide them as search, i.e. 
```
https://someDomain.io/?donateToken=yourToken&donateUrl=deploymentUrl&someAttribute=someValue
```
 (note above ```?``` indicating *location.search*, instead of ```#``` indicating *location.hash*).  

## Sync as get/post simplification

At this point it may be useful to have a quick peak at the syncDonate ES6 module, [syncDonate.mjs](https://github.com/episphere/donate/blob/main/syncDonate.mjs). This small library manages the parameter-capturing process described above, and then operates [post](https://github.com/episphere/donate/wiki/post) and [get](https://github.com/episphere/donate/wiki/get) calls by. a new function, ```sync```. Sync with no input argument behaves as a get, whereas sync with new data as the input argument behaves as a get the old data followed by a post of the new data:

```
cuurentData = await sync() // retrieves current data at the deployment/token location
```

```
oldData = await sync({new:data}) // 
```

## Example

We'll use the example of a user filling a questionnaire to demonstrate the use of ```sync()```. The simplest workflow starts with sending the user the URL of the questionnaire application parameterized with the token string and a donate deployment URL as parameters. 
```
https://danielruss.github.io/AppUsingQuest/#donateToken=dQ41eCQntBsBvX8ZkUEbyMAauivU0RbE&donateUrl=https://donate.jonasalmeida.repl.co
```
The webcast video below records the process of serving the questionnaire and discusses the nuances of providing the parameters as search or post.

[![](https://img.youtube.com/vi/P5SEOd8-a04/0.jpg)](https://youtu.be/P5SEOd8-a04)