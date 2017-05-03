## Adversaries
### Man In The Middle Attack 
Adversaries will attempt to break into our system by implementing a **man in the middle** attack. However, these adversaries at most will intercept encrypted data that will be difficult to decrypt because of our [Let's Encrypt](https://letsencrypt.org/) SSL certificate. To take extra precautions, we ensure that only encrypted message data will go through the SSL pipeline. Message plain text will never be present.  

## JSON Web Tokens (JWT)  
_"[JSON Web Tokens](https://jwt.io/) are an open, industrcy standard [RFC 7519](https://tools.ietf.org/html/rfc7519) method for representing claims securely between two parties."_  

In our case, the two parties are the user and the server. Whenever a user signs up or signs in to our application, a token is generated that will be included in every API call to authenticate the user.
