Testing directly from the github repository at https://episphere.github.io/donate, with web service at https://epidonate.jonasalmeida.repl.co. User tokens are kept at ```./data/tokens.txt```, admin tokens at ```.data/admin.txt```. **If you haven't done so, you may want to start at the beginning by setting the donate service first with [```.setUrl```](https://github.com/episphere/donate/wiki/setUrl)**.
### Purpose
To retrieve JSON file associated with a user token
### Syntax
```javascript
dona.get("<token>")
```
### Discussion
If the ```<token>``` is valid, 
```javascript
JSON.parse(await dona.get(`iFb2MoVF9wyxKLWeb7avxRwzdDugjY6x`))
```
 you'll get a response like
```javascript
{
   error: "Error: ENOENT: no such file or directory, open 'data/iFb2MoVF9wyxKLWeb7avxRwzdDugjY6x.json'",
   msg: 'A valid token was provided, but with no data assoc…ed with it. To GET data you have to POST it first'
}
```
that is, ... *To GET data you have to [POST it first](https://github.com/episphere/donate/wiki/post)*.

#### Admin harvest
If the ```<token>``` is for an administrator, ```.get``` will perform an admin harvest with the list of ```*.json``` files. This is how administrators know about donors. The harvest does not include reads of other file types, such as ```tokens.txt``` or ```admin.txt```. If the admin token was used to post first, say ```.post("<adminToken>",{lastPostedAt:Date()})```, then the contents are stored in a ```<adminToken>.admin``` file, which will be included in the harvest as ```.data```. Note using admin tokens to create ```.admin``` files does not expose them to other administrators because the file names harvested are only those with the ```.json``` sufix. This example is discussed in the webcast below.

#### Admin privilege

As will be detailed for ```.post``` (also detailed in teh manuscript, Table 1), a readWrite field in the data will control the ability of a donor to read and write the data submitted. Therefore, at times, a ```.get``` with admin privileges will be needed to unlock (or lock) the donated data. This is achieved with a particular syntax where the admin and the donor keys (as a doc parameter) are provided:

```javascript
dona.get("<adminToken>&doc=<donorToken>")
```

This pattern is discussed for both ```.get``` and ```.post``` in the [post entry](https://github.com/episphere/donate/wiki/post).

### Example
Using get as a donor and as admin. The former posts and gets data, the latter can also be used to harvest the list of ```.json``` files with the donations.

[![](https://img.youtube.com/vi/ojKQmVPIN6c/0.jpg)](https://youtu.be/ojKQmVPIN6c)

In the next video, about the ```.post```, we'll also cover how the donation can be locked or exposed with a readWrite field included with the data posted.

...