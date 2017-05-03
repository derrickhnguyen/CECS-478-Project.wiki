## Adversaries
### Man In The Middle Attack 
Adversaries will attempt to break into our system by implementing a **man in the middle** attack. However, these adversaries at most will intercept encrypted data that will be difficult to decrypt because of our [Let's Encrypt](https://letsencrypt.org/) SSL certificate.  

To take extra precautions, we ensure that only encrypted message data will go through the SSL pipeline. Message plain text will never be present.  

### JSON Web Tokens  
