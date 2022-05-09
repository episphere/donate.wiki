# epiDonate SDK documentation

Minimum token-based web-stack infrastructure (server-side, nodejs, FaaS) for data donation. This minimalist implementation seeks to abstract our efforts designing and implementing <a href="https://dceg.cancer.gov/research/who-we-study/cohorts/connect" target="_blank">DCEG Connect for Cancer Prevention Study</a>'s core <a href="https://github.com/episphere/connect" target="_blank">API ecosystem</a>.

## Implementation

The server itself is coded in a single file, [server.js](https://github.com/episphere/donate/blob/main/server.js), with a nodejs package.json configuration for starting it as [npm start](https://github.com/episphere/donate/blob/main/main.sh). This server has a single dependency on [node-fetch](https://www.npmjs.com/package/node-fetch) to account for FaaS environments not yet supporting native nodejs [*fetch*](https://blog.logrocket.com/fetch-api-node-js).

## SDK

The SDK methods are coded in [methods.js](https://github.com/episphere/donate/blob/main/methods.js), with the following being exported: 

```javascript
export {get,post,makeTokens,getParms,newToken,setUrl,setOauth,getOauth}
```

Three of them, ```getParms```, ```setUrl``` and ```makeTokens``` are client-side utilities, while the remainder 5 methods, **```get```, ```post``` ,```newToken``` , ```setOauth```,** and **```getOauth```** mediate calls to the API service. Each method mediates a single API call, which can be inspected in the [network tab](https://developer.chrome.com/docs/devtools/network) of the Web browser developer tools, which can be used from any programming environment able to make HTTP calls. This documentation, and specifically the **[Tutorial](https://github.com/episphere/donate/wiki/Tutorial)**, describe how the SDK defined by those 5 methods operates epiDonate deployments. 

In the reference implementation, these methods are imported by the standard script tag loading mechanism by [donation.js](https://github.com/episphere/donate/blob/main/donation.js) which automatically assigns them to a ```dona``` SDK object. This way developers have the choice of making the most of ES6 modules and the control of the SDK object name, or the convenience of straightforward script tag loading into their own web application.

## Workflow

The typical donation workflow starts with an invitation token being sent to a perspective donnor. What ensues is a state automata where agents with one of two roles, admin and user, orchestrate the contents of JSON files. A manuscript is under preparation with a detailed discussion so this diagram will have to do for now:

![workflow](https://user-images.githubusercontent.com/204769/165358449-882de773-374f-4581-95e4-c2e5bdbdaef2.png)

# [Tutorial](https://github.com/episphere/donate/wiki/Tutorial)

Each SDK method has an entry in this documentation, with an example section at the end. This section includes a video recorded while setting and using epiDonate in a cloud environment. As a result, a comprehensive tutorial can be assembled by exploring the documentation and screencasts in sequence, as described in the [tutorial](https://github.com/episphere/donate/wiki/Tutorial).

