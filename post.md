### Purpose
To post JSON data into ```./data/<token>.json```
### Syntax
```javascript
dona.post("<token>",{helloAt:Date()})
```
### Discussion
If the json data includes a ```.readWrite``` filed, you can use it to set a sub-field read or write to true or false. So the user has a measure of control about the nature of the donation. For example, a write:false will freeze the data, and read:false hides it. Admins can still overrule these settings by changing the corresponding values in the data, i.e. admin tokens can repost the data structure with the new values as ```doc=<token>```.
### Example
...