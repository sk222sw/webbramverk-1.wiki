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

To use the API these headers should be included:  
Content-Type: application/json  
API-key: your_api_key  
Authorization: Bearer your_web_token

**Get all thefts**  
URL: https://bike-theft.herokuapp.com/api/thefts  
Method: GET  

**Limit and offset**  
Parameters that can be used when fetching all thefts.  
Limit = How many thefts that will be returned  
Offset = Pagination  
Url: https://bike-theft.herokuapp.com/api/thefts?limit=2  
Url: https://bike-theft.herokuapp.com/api/thefts?offset=2  
Url: https://bike-theft.herokuapp.com/api/thefts?limit=2&offset=3  

**Search by theft description**  
Url: https://bike-theft.herokuapp.com/api/thefts?description={{description}}  
Method: GET  

**Search for nearby thefts (from latitude and longitude)**  
Url https://bike-theft.herokuapp.com/api/thefts?thefts_near={{latitude}},{{longitude}}  
Method: GET  

**Get one theft**  
URL: https://bike-theft.herokuapp.com/api/thefts/:id
Method: GET

**Create a theft**  
URL: https://bike-theft.herokuapp.com/api/thefts/
Method: POST  
Body:  
    `{
        "theft": {
            "description": "vid vattenpölen",
            "time": "2002-12-02",
            "latitude": "56.741924",
            "longitude": "15.933407",
            "tags": [
                { "name": "katt" },
                { "name": "hund" }
            ]
        }
    }`

**Delete a theft**
URL: https://bike-theft.herokuapp.com/api/thefts/:id  
Method: DELETE

**Update a theft**  
URL: https://bike-theft.herokuapp.com/api/thefts/:id  
Method: PUT  
Body:  
`{
    "theft": {
        "description": "en uppdaterad stöld",
        "time": "2003-12-02",
        "latitude": "55.741924",
        "longitude": "18.933407",
        "tags": [
            { "name": "mörkt" }
        ]
    }
}`

**Get a theft's tags**  
Url: https://bike-theft.herokuapp.com/api/thefts/:id/tags  
Method: GET  

**Get a theft's position**  
Url: https://bike-theft.herokuapp.com/api/thefts/:id/positions  
Method: GET  

**Get all tags**  
Url: https://bike-theft.herokuapp.com/api/tags  
Method: GET  

**Get one tag**  
Url: https://bike-theft.herokuapp.com/api/tags/:id  
Method: GET  

**Get thefts by tag**  
Url: https://bike-theft.herokuapp.com/api/tags/:id/thefts  
Method: GET  

**Get all creators**  
Url: https://bike-theft.herokuapp.com/api/creators  
Method: GET  

**Get one creator**  
Url: https://bike-theft.herokuapp.com/api/creators/:id  
Method: GET  

**Get all positions**  
Url: https://bike-theft.herokuapp.com/api/positions  
Method: GET  

**Get one position**
Url: https://bike-theft.herokuapp.com/api/positions/:id  
Method: GET  
