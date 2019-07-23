So many ways to prove yourself legit. But it seems like they boil down to: password, or not.

Passwords? Not Passwords: Oauth, OpenID, SAML, FIDO, JWT

### Oauth

### OpenID

### SAML

### FIDO

The Fast Identity Online (FIDO) Alliance has created two protocols to facilitate online authentication :

**UAF** works with both native applications and web applications, focuses on passwordless authentication, and takes advantage of existing security technologies present on devices for authentication including fingerprint sensors, cameras(face biometrics), microphones(voice biometrics), Trusted Execution Environments(TEEs), Secure Elements(SEs) and others.

**U2F** works with web applications and augments password-based authentication using a hardware token (typically USB) that stores cryptographic authentication keys and uses them for signing, allowing the addition of a second factor to existing password-based authentication. It also provides protection against phishing by using the URL of the website to lookup the stored authentication key.

Both protocols are based on a public key cryptography challenge-response model.

### JWT

`header.payload.signature`

#### 2-part header: 
type of the token (=JWT) and the signing algorithm being used, such as HMAC SHA256 or RSA

#### Payload contains claims
Claims are statements about an entity (typically, the user) and additional data. There are three types of claims:
* registered:predefined
* public:should be defined via URI or registry
* private claims: custom, defined between parties
#### Signature

### Password Managers

And then there are password managers which are kind of both?

