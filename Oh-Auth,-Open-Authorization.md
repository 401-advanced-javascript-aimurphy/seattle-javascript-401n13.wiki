# OAUTH is your valet key

**authorization without sharing authentication:**

> _I don't know you, but I will trust the provider on what you are allowed to do_

If you have a really nice car with all the bells and whistles, you probably have a valet key--which I'd never heard of because I drive a base model jetta. Anyhow, the valet key allows somebody, like a valet, limited access to your vehicle. It's kind of like a form of interface segregation _([see wiki on SOLID principles](http://comingsoon))_ where you have the real key that gives you all the features, but your valet only need ot be able to park your car--not rummage through the trunk or checkout your gps or whatever fancy cars have. 

Oauth does something similar. It creates this limited access key that still gives enough about you the user to validate you, but doesn't share all of your important stuff. So there are 3 major players:
* Client, that's you, the user
* Consumer, that's the 3rd party website
* Service provider, the site that you're resources are located

sources:

[oauth2 simplified](https://aaronparecki.com/oauth-2-simplified/)

[build a node(simple rest) API w/ oauth](https://developer.okta.com/blog/2018/08/21/build-secure-rest-api-with-node)

[oauth2 with google APIs](https://developers.google.com/identity/protocols/OAuth2)

[oauth server side w/ google](https://developers.google.com/identity/protocols/OAuth2WebServer)

[openID on google](https://developers.google.com/identity/protocols/OpenIDConnect)

[seriously, wikipedia](https://en.wikipedia.org/wiki/OAuth)