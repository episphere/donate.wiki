### Purpose
To post JSON data into ```./data/<token>.json```
### Syntax
```javascript
dona.post("<token>",{helloAt:Date()})
```
### readWrite
If the json data includes a ```.readWrite``` filed, you can use it to set a sub-field read or write to true or false. So the user has a measure of control about the nature of the donation. For example, a ```write:false``` will freeze the data, and ```read:false``` hides it. Admins can still overrule these settings by changing the corresponding values in the data, i.e. admin tokens can repost the data structure with the new values as ```doc=<token>```.

Let's donate data with explicit read and write parameters (by default both are ```true```)

```javascript
x = {someData:[1,2,3,4,5],atDate:Date(),readWrite:{read:true,write:true}};
dona.post("<donorToken>",x)
```
so reading it back will be straight forward
```javascript
y = JSON.parse(await dona.get("<donorToken>"))
```
let's now change read to ```false```
```javascript
y.readWrite.read=false
```
and post it:
```javascript
JSON.parse(await dona.post("<donorToken>",y))
```
With the result that reading the donnation was locked by the donor:
```javascript
JSON.parse(await dona.get("<donorToken>"))
```
generates this error:
```javascript
{error: 'reading blocked'}
```

### Admin privilege

In the example above, read was locked by the donor (but not write, give it a try), which an admin can overrule: 
```javascript
JSON.parse(await dona.get("<adminToken>&doc=<donorToken>"))
```
The admin can also use the same syntax to unlock the read with a priviledged ```.post```,
```javascript
JSON.parse(await dona.post("<adminToken>&doc=<donorToken>",x))
```
and the record is now again available for reading by the donor:
```javascript
JSON.parse(await dona.get("<donorToken>"))
```
The same pattern applies to *write*, both blocking and support for admin privilege. Give it a try. This example is covered in the example webcast below

### Example
[![](https://img.youtube.com/vi/02Qo5BWJUGM/0.jpg)](https://youtu.be/02Qo5BWJUGM)