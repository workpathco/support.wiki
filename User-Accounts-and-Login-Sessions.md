## Understanding Login Sessions
##### Creating Access Token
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
Authorization: Basic ZGVtb25zdHJhdGlvbi1jcmVkZW50aWFsOmRlbW9wYXNzd29yZA==
Content-Type: application/x-www-form-urlencoded
Cache-Control: no-cache
Postman-Token: 52eda7fc-e384-d28e-2d01-198fc3cad01e

username=pbotomist%40example.com&password=DemoPassword&scope=userapp&grant_type=password
```

* **Response**
_Assuming everything above is good and confirmed you will get a response containing the tokens you need to use for all your requests throughout the API session._

  * **access_token**   //use that on all requests in the header section in the format of "Authorization:Bearer {{access_token}}
  * **refresh_token** //you will need that for Refresh Token to maintain your session's uptime.
  * **access_token_expires_at** //timestamp, Lets your platform know when will the session expire should a refresh not be requested (see: Refresh Token)
  * user_id
  * refresh_token_expires_at
  * token_type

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

## What can you do?
_We'll display what is possible for the Role: Everyone which the Generic permissions for everyone using our API_
* **Information you can obtain through API**
  * Information about your orgnaization
  * Published appointments.
  * List of all equipments.
* You can retrieve and edit entries created by you
  * Appointments

* **Retrieve and Edit User Specific Information**
_Get specific information about your user (you have to be logged in as the user you want to obtain the information for)._
  * User
  * Vendor
  * PSC
  * Inventory

*  **Create New entities:**
   * Devices
   * Update Location
   * Upload Profile Picture
   * Upload Documents
   * Assign People to your organization