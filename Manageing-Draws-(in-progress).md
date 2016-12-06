## Create New Appointment
*Login via POST /token*
*Note that you will obtain the "access_token" needed bellow when logging in, and the token will expire in 15 minutes unless refreshed. (See: User Accounts and Login Sessions)*

URL: POST https://api-demo.iggbo.com/appointments
Headers:
* Authorization:Bearer {{access_token}}
* Content-Type:application/json

**Body format is RAW in style of JSON the following examples includes explaination of each attribute.**


{  


  "type": "Single",  
**Can be any of Single/Event/IOP, is case-sensetive**  


  "time": "2016-11-24T13:00:00.511Z",  
**Time format in ISO, Timezone (Z) can vary, example: 511Z for -5 UTC**  


  "location": {    
**Object can be created with the appointment or retrieve existing address via "id":"[id]"**  
    "label": "Home",   
    "street": "2575 Homeview Dr",    
    "street2": "Suite 101",   
**Street2 is Optional value**  
    "city": "Richmond",  
    "state": "Virginia",  
    "zip": "23294",  
    "country": "United States",  
    "phone": "8044207151"  
  },  


  "subject": {   
**Object can be created with the appointment or retrieve existing subject(s) via "id":"[id]"**  
    "first_name": "Test",  
    "last_name": "Patient",  
    "dob": "1977-03-01",  
    "gender": "undisclosed",  
    "phone": "718-321-1234",  
    "email": "iggbodiam@yopmail.com", 

 
    "addresses": [    
**Array can contain multiple address objects, can be created with the appointment or retrieve each object via "id":"[id]"**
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


    "tags": [     
**Retrieve mentioning existing tag(s)via "id":"[id]", Tag per object.**  
      {  
        "id":1001  
      },  
      {  
      	"id":1002  
      },  
      {  
      	"id":1003  
      }  
    ]  
  },  


  "services": [   
**Retrieve mentioning existing service(s) via "id":"[id]", Service per object.**  
    {  
      "id": 1001  
    }  
  ]  
}       