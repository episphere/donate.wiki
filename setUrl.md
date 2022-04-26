Testing SDK directly from https://episphere.github.io/donate, where methods.js is imported as ```dona```.
### Purpose
```.setUrl``` sets the URL for the epiDonate service. The url is kept on a private [```serviceUrl```](https://github.com/episphere/donate/blob/main/methods.js#L3) variable that this method manages: ```.setUrl()``` used without an imput argument will setrieve its value, otherwise it will set it to the new value provided.
### Syntax

```javascript
dona.setUrl()
```
### Discussion
By default, serviceUrl is set for a local service at http://localhost:3000. This could, for example be reset to ```https://epidonate.jonasalmeida.repl.co```.
### example