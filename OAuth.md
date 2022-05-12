## Purpose
Two methods, ```.setAuth``` and ```.getAuth```, associate and manage a link between a user's Oauth's credentials and the tokens that mediate them. When the auth is set, the corresponding token is also reset, by renaming existing json data files, and by replacing the corresponding token in ```./data/tokens.txt```. The rationale for this mechanism is that the new token is only immediately available to the donor able to generate a valid OAuth2 bearer token. This connection is managed by a new set of files in the ```./oauth``` directory. This will become clearer by going through the process of setting and getting tokens for oauth validated ids.

## Syntax

### setAuth

Setting a connection between an authenticated id and a token requires the generation of a temporary bearer token by an [OAuth2 service](https://developers.google.com/identity/protocols/oauth2), such as Google's. This is the same mechanism Google uses to mediate access to [its own APIs](https://developers.google.com/oauthplayground/). Since many institutional user ids have their internal Single Sign On (SSO) mapped to Google's authentication, you will be able to use the illustrative application below with a wide range of identities. The user will be able to use the regular login mechanism availabel to a regular Gmail, and also accounts in organizations mapped to it. The configuration of the login service will therefore satisfy the access criteria set by the authentications service - such as two factor, domain origination, and processing the login via a SSO. To illustrate the process, an authentication application was set for the episphere domain at <a href="https://episphere.github.io/oauth" target="_blank">episphere.github.io/oauth</a>. The design of epiDonate is therefore set to delegate the login process to a trusted authority. To make this point that trust is delegated to the native authentication service, in the webcast below the most restrictive example will be demonstrated, by logging in through the OAuth2 of an NIH US government account. 

![](https://episphere.github.io/donate/oauthStart.png)

The essence of the OAuth2 process is fairly simple and can be implemented in [less than a dozen lines of code](https://github.com/episphere/oauth/blob/main/oauth.js). After clicking on the ```Start``` button and going through the authentication process, the authenticated user id is associated with a temporary bearer token:

![](https://episphere.github.io/donate/oauthSnapshot.png)

That bearer token can now be retrieved (click the Copy button to copy it to clipboard) and used to set an association between the public user id and a new donate token:

```javascript
dona.setOauth("<token>","<bearer token>","<optional new token>")
```

As the webcast example below will illustrate, this simple command will verify the user id associated with the bearer token, and the result will be committed to a new file in the ```./oauth``` directory, named ```<user id>.json```.

### getAuth

Once the link between a Google user ID is established, the corresponding token can be retrieved simply by logging into your project's OAuth2 Application, to generate a valid bearer token.

```javascript
dona.getOauth("<bearer token>")
```

If, instead of the bearer token, an administrative token is used, the oauth id is expected as the second input argument. Note that this gives an administrtor the ability to read donor id profiles, but not of changing them in any way.


```javascript
dona.getOauth("<admin token>","<oauth id>")
```


## example

[![](https://img.youtube.com/vi/CYCraMutK-Y/0.jpg)](https://youtu.be/CYCraMutK-Y)
