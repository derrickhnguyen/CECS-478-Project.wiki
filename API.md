Our API is simple, but effective. We try to be as minimalistic as possible to ensure only the necessary information is needed for each API call.  

Here's a list of the API:  
* **`POST /requestSaltAndChallenge`** 
* **`POST /validateTag`**
* **`POST /signup`**
* **`GET  /chat/:otherUserID`**
* **`GET  /allChat`**
* **`PUT  /chat`**
* **`POST /chat`**
* **`GET  /userIdByEmail`**
* **`GET  /userByEmail`**
* **`GET  /userNameById`**  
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

**`POST /validateTag`**  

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
---
### Signup User  
**`POST /signup`**  

Signs up a new user:  

```
Response 201:
{
  "token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiI1OTBhMDQ5MWQ5MmE2MTQyYjZjNDUxNDQiLCJpYXQiOjE0OTM4Mjg3NTQzMDZ9.qO1-W9GPw7_YCgBJeRv46BbNKt-d6G1U4Q7UDNPHH5s",
  "firstname": "John",
  "lastname": "Do"
  "id": "590a0491d92a6142b6c45144"
}
```
---
### Get Chat 
**`GET  /chat/:otherUserID`**  

Gets chat between two users:  

```
Response 200:
[
  {
    "_id":"590a0606db6a6642db38f591",
    "senderID":"590a053adb6a6642db38f58f",
    "receiverID":"590a0491d92a6142b6c45144",
    "isRead":false,
    "message":
    {
      "aesObjString": "U2FsdGVkX18v14bjQfQhg2IRi+AOujwvH6wwfsNCbuaUGftXId4jP5jXnM8WnkpT",
      "rsaCipherText": "0d5194df0e52b297b2bc3f5038ccf9aa8e110a0e7190a32c10f20bc392949b7c424b8ebc7790ce3f33c67a6d7d6ddc5ab2b8365ee36c8f52d18200008675b63794a653cc3f9e8777e38d110f83495549d0b48c1a647ed058159fb974653941732e96c88ba9de6dae795d3976e5b02ac614d04826548dfa3aa82f1cd841e26fed6eba5a87709e954155a345d99309c1f7718b55c2aa27be77006a22c9223b90cdec3198dded72b18268fb78b6135e5a7562bbaa897f8816749d8f7d4df530849c4d19f0d9cda8e4f56bf1724d0a5d474342f54c1fe38d2029b76d5d132fa09c8bfeeb9009730956b1adca11cbabbd35c4655ab9448d238b9f23864fd2e2f3c8a7",
      "aesCipherText": "62118be00eba3c2f1fac307ec3426ee69419fb5721de233f98d79ccf169e4a53",
      "hmacTag": "97ec11fb2d71c900da7af629ce094392dcd398c2520a17ecd632a4c0f7336475"
    }
  },
  {
    "_id": "590a060edb6a6642db38f592",
    "senderID": "590a053adb6a6642db38f58f",
    "receiverID":"590a0491d92a6142b6c45144",
    "isRead":false,
    "message":
    {
      "aesObjString": "U2FsdGVkX19NIerWspw3Jm+ANoenhFbDKYF+1rBV4npF9Fh4lFU158tWW6z9elJ7",
      "rsaCipherText": "42ddf84e0275afbf87fb79b8ee4fd5e4229620323ac61a43f121979ec5d973ad407df0ab67ed5f54165fd8892c3b8ddac1bada6065472cc18e93db1b18034b2ca1fb69e1ad0a18eaaa017b2f972fff9aced53163a409efd0ce9be7a9028f1cd065d73642c769d9277a49719abc8971a5ffa4bf382a0dfd2815a4a98bebff5c8e3048911fd6f8a146875e4365ae4dea8880caeabf1413074137e2ff26924515af43559fd37aeb58a8eae5b28267c83a600098021399b605c1e6684d1a844493a14d1e3c77001d2a910a0dea51eab436684220b4485575011739f7f0a491f2fc19620dcaf7bd8b2cb9bd619d10fd6de451bd19201b219447a6c7369ecf6ac119ea",
      "aesCipherText":"6f803687a78456c329817ed6b055e27a45f45878945535e7cb565bacfd7a527b",
      "hmacTag": "a61bd53d8a53decb179d4b489624346876d7fc02e363c7614d2d94459ad9777e"
    }
  }
]
```
---
### Get All Chat  
**`GET /allChat`**  

Gets all chats of a user:  

```
Response: 200
[ 
  { 
    _id: 590a05dadb6a6642db38f590,
    chatID: '590a0491d92a6142b6c45144:590a053adb6a6642db38f58f',
    __v: 0,
    messages: [ 
      590a0606db6a6642db38f591,
      590a060edb6a6642db38f592
    ],
    users: [
      590a053adb6a6642db38f58f,
      590a0491d92a6142b6c45144 
    ]
  },
  {
    _id: 590a0a364fe03e438faff4ee,
    chatID: '590a053adb6a6642db38f58f:590a09d74fe03e438faff4ed',
    __v: 0,
    messages: [
      590a0a704fe03e438faff4ef
    ],
    users: [
      590a09d74fe03e438faff4ed,
      590a053adb6a6642db38f58f 
    ] 
  } 
]
```
---
### Add Message  
**`PUT /chat`**  

Adds a message to a chat:  

```
Response: 201 "New message successfully saved to chat."
```
---
### Create A New Chat  
**`POST /chat`**  

Creates a new chat:
```
Response: 201 "New chat created successfully"
```
---
### Get User ID by Email
**`GET /userIdByEmail`**  

Get a user's ID by his/her email:  

```
Response: 200
590a170560cb484920e2dcfc
```
---
### Get User Object By Email
**`GET /userByEmail`**  

Get information about a user by email:  

```
Response: 200
{
  "firstname": "Jane",
  "lastname": "Do",
  "id": "590a170560cb484920e2dcfc"
}
```
---
### Get User Name By ID
**`GET /userNameById`**  

Get User's name by email:  

```
Response 200:
{
  "firstname": "Jane",
  "lastname": "Do"
}
```