## Assets and Stakeholders  
The **assets** that we are protecting are the user messages. The **stakeholders** that we are protecting are our users.

---

## Adversaries
#### Man In The Middle Attack 
Adversaries will attempt to break into our system by implementing a **man in the middle** attack. However, these adversaries at most will intercept encrypted data that will be difficult to decrypt because of our [Let's Encrypt](https://letsencrypt.org/) SSL certificate. To take extra precautions, we ensure that only encrypted message data will go through the SSL pipeline. Message plain text will never be present.  

#### Evil Maid Attack
Every user in the application has a private key and a public key. To access any user messages, adversaries must obtain the user's private key which the users will safely store. Attempting to brute force RSA encrypted messages is horrendously difficult, but possible. It is the user's responsibility to safely store their private key so no adversary can get a hold of it. Our application does not protect users from offline attacks, such as **evil maid attack**.  

---
## Use Case  
![Use Case](https://github.com/derrickhnguyen/CECS-478-Project/blob/master/images/user-case.PNG)  


## JSON Web Tokens (JWT)  
_"[JSON Web Tokens](https://jwt.io/) are an open, industrcy standard [RFC 7519](https://tools.ietf.org/html/rfc7519) method for representing claims securely between two parties."_  

In our case, the two parties are the user and the server. Whenever a user signs up or signs into our application, a token is generated that will be included in every API call to authenticate the user. The reason why tokens are more beneficial than cookies is because cookies are stuck to a single domain. Tokens are great with distributed systems that have many different domains and servers that users need to communicate with.  

Here is how the authentication process works:  

![Authentication Process](https://github.com/derrickhnguyen/CECS-478-Project/blob/master/images/authentication-process.PNG)  
_Image courtesy of [Stephen Grider](https://github.com/StephenGrider)_  

---

## Challenge Response Authentication  
The purpose of **challenge response authentication** is to prevent user passwords from being intercepted by a **man in the middle attack**. Even with SSL, it is always better to take extra precautions.  

![Challenge Response Authentication](https://github.com/derrickhnguyen/CECS-478-Project/blob/master/images/challenge-response-authentication.PNG)  

Initially, when a user signs up for our application, their password will be salted and hashed with [bcrypt](https://www.npmjs.com/package/bcryptjs). It will then be saved in the database along with the salt. Whenever a user signs in, their password that they inputted will stay in the client application and the server responds with the user's salt and a challenge (random piece of string).  

The client application will use the salt and hash it with the password that the user inputted. Then, a tag will be created with the hashed password and challenge and be sent back to the server. If the client tag is identical to the tag that the server generated, then the user is authenticated.