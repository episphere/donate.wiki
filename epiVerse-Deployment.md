### Purpose
How to juggle multiple backends at the same time: the **epiVerse scenario**.
### Multiple deployments
So far we've been testing individual methods with the default ```dona``` module. This describes the basic use to engage a single deployment. A more generic use would require the ability simultaneously engage multiple epiDonate deployments. That functionality is supported by epiDonate SDK as the prototypal class ```deployment```.

```javascript
deployment = (await import('https://episphere.github.io/donate/methods.js')).deployment
```
