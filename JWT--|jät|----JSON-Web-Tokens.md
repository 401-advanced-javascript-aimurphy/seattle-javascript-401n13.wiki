JWT will format the information into a json object, which can be either signed, encrypted or both.

To sign a token you'll do this digitally either using a secret (via HMAC algorithm) or a key pair (using RSA or ECDSA). If a token is signed, but not encrypted, everyone can read the contents of the token. If it is encrypted it can provide secrecy between parties. 

### Use Cases

**Authorization,** this is the most common use. Once a user is logged in and receives a token, it is included in all subsequent requests and gives that user access to any routes, services, and resources permitted by that token.

**Info Exchange,** JWTs are a great way to securely pass data between parties because the signatures is a protective measure to ensure the senders are who they say they are and that the content hasn't been tampered with, since the signature is calculated by the header and payload.

### Structure:

In its compact form, every jwt is made of 3 parts separated by dots:

#### `header.payload.signature`

**header** contains the token type, jwt, and the signing algorithm, which can be HMAC SHA256 or RSA, and it might look something like this:
```
{
  "alg": "HS256",
  "typ": "JWT"
}
```
**payload** holds the claims. Claims are the info about the entity or user, and they come in 3 flavors:

registered - predefined but not mandatory (iss, exp, sub, aud): only 3 char long because jwt is compact!

public - 

private

**footer**