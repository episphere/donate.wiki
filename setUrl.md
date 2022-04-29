Testing SDK directly from https://episphere.github.io/donate, where methods.js is imported as ```dona```.
### Purpose
```.setUrl``` sets the URL for the epiDonate service. The url is kept on a private [```serviceUrl```](https://github.com/episphere/donate/blob/main/methods.js#L3) variable that this method manages: ```.setUrl()``` used without an imput argument will setrieve its value, otherwise it will set it to the new value provided.
### Syntax

```javascript
dona.setUrl()
```
### Discussion
By default, serviceUrl is set for a local service at http://localhost:3000, as can be verified by checking:
```javascript
dona.setUrl()
```
This could, for example, be reset to https://epidonate.jonasalmeida.repl.co by doing
```javascript
dona.setUrl("https://epidonate.jonasalmeida.repl.co")
```
The URL of the epiDonate service can then be verified by using the same command without an input argument.

### Example
There is a [public deployment of epiDonate](https://replit.com/@jonasalmeida/donate) (click to make sure it is running and keep an eye on the Files tab to the top). This deployment exposes all the files for public inspection, in order to make the inner workings of epidonate clear. Let's give it a try
```javascript
 dona.setUrl("https://donate.jonasalmeida.repl.co")
```

[![](https://img.youtube.com/vi/5qd_yFpTkHc/0.jpg)](https://youtu.be/5qd_yFpTkHc)
...