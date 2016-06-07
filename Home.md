# API Documentation

## Postman collection 
[Collection](https://www.getpostman.com/collections/afa75093987e996402e5)

## Get started

1. First register a user at [bike-theft](https://bike-theft.herokuapp.com) or use the default one below  
2. Create an app and copy the API-key.

... or you can use the default:  
email: so@nny.com  
password: hej  
API-key: Z-QJ43o-1yrXmb_NRFJCtQ

### Fetch a JSON Web Token

URL: https://bike-theft.herokuapp.com/knock/auth_token  
Method: POST  
body: `{  
  "auth": {  
    "email": "so@nny.com",
    "password": "hej"
    }
}`

