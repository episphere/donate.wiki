# epiDonate SDK documentation

Minimum token-based web-stack infrastructure (server-side, nodejs, FaaS) for data donation. This minimalist implementation seeks to abstract our efforts designing and implementing <a href="https://dceg.cancer.gov/research/who-we-study/cohorts/connect" target="_blank">DCEG Connect for Cancer Prevention Study</a>'s core <a href="https://github.com/episphere/connect" target="_blank">API ecosystem</a>.

## Implementation

The server itself is coded in a single file, [server.js](https://github.com/episphere/donate/blob/main/server.js), with a nodejs package.json configuration for starting it as [npm start](https://github.com/episphere/donate/blob/main/main.sh). This server has a single dependency on [node-fetch](https://www.npmjs.com/package/node-fetch) to account for FaaS environments not yet including a native nodejs [*fetch*](https://blog.logrocket.com/fetch-api-node-js).