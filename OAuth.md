## Purpose
Two methods, ```.setAuth``` and ```.getAuth```, associate and manage a link between a user's Oauth's credentials and the tokens that mediate them. When the auth is set, the corresponding token is also reset, by renaming existing json data files, and by replacing the corresponding token in ```./data/tokens.txt```. The rationale for this behavior is that the new keys will not be known to anyone apart from the donor with a valid OAuth2 bearer token. This connection is managed by  a new set of files in the ```./oauth``` directory. This will become clearer by going through the process of setting and getting the connection between oauth validated user ids and donor tokens.

## Syntax

### setAuth

Setting a connection between an authenticated id and a token requires the generation of a temporary bearer token by an [OAuth2 service](https://developers.google.com/identity/protocols/oauth2), such as Google's. This is the same mechanism Google uses to mediate access to [its own APIs](https://developers.google.com/oauthplayground/).

![](https://episphere.github.io/donate/oauthSnapshot.png)

### getAuth

## example