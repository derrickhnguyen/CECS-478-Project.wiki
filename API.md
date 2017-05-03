Our API is simple, but effective. We try to be as minimalistic as possible to ensure only the necessary information is needed for each API call.  

Here's a list of API:  
* **POST /requestSaltAndChallenge** 
* **POST /validateTag**
* **POST /signup**
* **GET  /chat/:otherUserID**
* **GET  /allChat**
* **PUT  /chat**
* **POST /chat**
* **GET  /userIdByEmail**
* **GET  /userByEmail**
* **GET  /userNameById**  
---
### Signin User  
**`POST /requestSaltAndChallenge`** 

Step 1 of login authentication:
 
```
Response: 200
{
  "salt": "$2a$10$55hsziieXVRSXeP0orAhz.",
  "challenge": "psQnPapm7mC7FvLcaC7AvgVkCmpeGzRU"
}
```  

Step 2 of login authentication:  

```
Response: 200
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI1OTA5ZmZlMDI2OGQzZjczYjVlZDJjM2UiLCJpYXQiOjE0OTM4Mjc4ODk2NDh9.xz7yg3qryL_4bVCzu-hGFlPPSSNo50ERcmsvMsYeqtQ",
  "firstname": "John",
  "lastname": "Do",
  "id": "5909ffe0268d3f73b5ed2c3e"
}
```
    



