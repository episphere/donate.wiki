# epiDonate SDK documentation

Minimum token-based web-stack infrastructure (server-side, nodejs, FaaS) for data donation. This minimalist implementation seeks to abstract our efforts designing and implementing <a href="https://dceg.cancer.gov/research/who-we-study/cohorts/connect" target="_blank">DCEG Connect for Cancer Prevention Study</a>'s core <a href="https://github.com/episphere/connect" target="_blank">API ecosystem</a>.

## Implementation

The server itself is coded in a single file, [server.js](https://github.com/episphere/donate/blob/main/server.js), with a nodejs package.json configuration for starting it as [npm start](https://github.com/episphere/donate/blob/main/main.sh). This server has a single dependency on [node-fetch](https://www.npmjs.com/package/node-fetch) to account for FaaS environments not yet including a native nodejs [*fetch*](https://blog.logrocket.com/fetch-api-node-js).

## SDK

The SDK methods are coded in [methods.js](https://github.com/episphere/donate/blob/main/methods.js), with the following being exported: 

```javascript
export {get,post,makeTokens,getParms,newToken,setUrl,setOauth,getOauth}
```

Three of them, ```getParms```, ```setUrl``` and ```makeTokens``` are client-side utilities, while the remainder 5 methods, ```get```, ```post``` ,```newToken``` , ```setOauth```, and ```getOauth``` mediate calls to the API service.

