## Understanding Login Sessions
##### First, you'll need to create an Access Token
* POST https://api-demo.iggbo.com/token
* **Authorization**
Type: Basic Auth
  * Username: {{APIKey}} //Replace with API Key Iggbo supplies
  * Password: {{API Pass}} //Replace with API Password Iggbo supplies
* **Body**
_Type: x-www-form-urlencoded_
  * username: {{email}} //Replace with your own email
  * password: {{password}} //Replace with your own password
  * scope: userapp
  * grant_type: password

```
POST /token HTTP/1.1
Host: api-demo.iggbo.com
Authorization: Basic ZGVtb456335441jcmVkZW50aWFsOmRlbW9wYXNzd29yZA==
Content-Type: application/x-www-form-urlencoded
Cache-Control: no-cache
username=person%40example.com&password=DemoPassword&scope=userapp&grant_type=password
```

* **Response**
_Assuming everything above is good and confirmed you will get a response containing the tokens you need to use for all your requests throughout the API session._

  * **access_token**   //use that on all requests in the header section in the format of "Authorization:Bearer {{access_token}}
  * **refresh_token** //you will need that for Refresh Token to maintain your session's uptime.
  * **access_token_expires_at** //timestamp, Lets your platform know when will the session expire should a refresh not be requested (see: Refresh Token)
  * user_id
  * refresh_token_expires_at
  * token_type

```
{
  "access_token": "3c7be997-39b2-474e-b345-f6083dd13629",
  "refresh_token": "8317027c-1c64-43a5-9d9a-57299b5d0ad6",
  "access_token_expires_at": "2016-12-23T16:24:56.239Z",
  "refresh_token_expires_at": "2016-12-25T16:09:56.239Z",
  "user_id": 1004,
  "token_type": "Bearer"
}

```




##### Refresh Token
_Similar to creating an access_token but without the use of your user information, this is useful for extending your sessions without re-supplying your user information automatically_
* POST https://api-demo.iggbo.com/token
* **Authorization**
_Same as Access_token_
* **Body**
_Type: x-www-form-urlencoded_
  * scope: userapp
  * grant_type: **refresh_token** //instead of password.
  * refresh_token:**{{refresh_token}}** //Replace with refresh token supplied for existing session.

* **Response**
_Same as access_token response._


## [Next, let's create an Appointment] (https://github.com/iggbo/support/wiki/Creating-Appointments)