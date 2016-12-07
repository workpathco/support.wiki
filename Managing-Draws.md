#### Logging in
* Login via POST /token*
* You will obtain the "access_token" needed bellow when logging in, and the token will expire in 15 minutes unless refreshed. (See: User Accounts and Login Sessions)*

#### Creating an Appointment
URL: POST https://api-demo.iggbo.com/appointments
##### Headers:
* Authorization:Bearer {{access_token}}
* Content-Type:application/json

##### Body
* format is RAW in style of JSON the following examples includes explaination of each attribute.  
* Type can be any of Single/Event/IOP, is case-sensetive.
```
{  
  "type": "Single", 
  ```
* Time format in ISO, Timezone (Z) can vary, example: 511Z for -5 UTC.
```
  "time": "2016-11-24T13:00:00.511Z",  
```
* Location can be created with the appointment or retrieve existing address via "id":"[id]"
* Street2 is Optional.
```
  "location": {    
    "label": "Home",   
    "street": "2575 Homeview Dr",    
    "street2": "Suite 101",  
    "city": "Richmond",  
    "state": "Virginia",  
    "zip": "23294",  
    "country": "United States",  
    "phone": "8044207151"  
  },  
```
* Subject is created with the appointment
* Address of subject is created with the appointment, or can retrieve existing entry via  "id":"[id]"
* Street2 is Optional.
```
  "subject": {   
    "first_name": "Test",  
    "last_name": "Patient",  
    "dob": "1977-03-01",  
    "gender": "undisclosed",  
    "phone": "718-321-1234",  
    "email": "iggbodiam@yopmail.com", 
    "addresses": [    
      {  
        "label": "Home",  
        "street": "2575 Homeview Dr",  
        "street2": "Suite 101",  
        "city": "Richmond",  
        "state": "Virginia",  
        "zip": "23294",  
        "country": "United States",  
        "phone": "8044207151"  
        }  
    ],  

  },  
```
* Mutliple services can be retrieved as multiple objects in array. via  "id":"[id]"
```
  "services": [   
    {  
      "id": 1001  
    },
    {  
      "id": 1002
    },
    {  
      "id": 1003
    }
  ]  
}     
```
---
Check out the Apiary documentation if you don't find what you're looking for here, or contact [support@iggbo.com](mailto:support@iggbo.com) for questions or concerns.