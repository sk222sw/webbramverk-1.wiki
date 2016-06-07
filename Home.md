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

This returns a something like this `{"jwt":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJleHAiOjE0NjU0MjI5NDksInN1YiI6MX0.c7vUkVpoFdHh2yvX1TBFHlXg1HbfwilQ50gvhQalVmU"}`

## API End points

**Get all thefts**

URL: https://bike-theft.herokuapp.com/api/thefts  
Method: GET  
Headers: Content-Type: application/json, API-key: Z-QJ43o-1yrXmb_NRFJCtQ