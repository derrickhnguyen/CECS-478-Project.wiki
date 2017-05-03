## Adversaries
### Man In The Middle Attack 
Adversaries will attempt to break into our system by implementing a **man in the middle** attack. However, these adversaries at most will intercept encrypted data that will be difficult to decrypt because of our [Let's Encrypt](https://letsencrypt.org/) SSL certificate.  

Adversaries will have an even more difficult time trying to intercept message data because before these message data go through the SSL pipeline, they will already be encrypted on the client application. Message plain texts will never go through  the SSL pipeline, so users can be ensured that they messages are secured.