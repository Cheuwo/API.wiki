# Cheuwo API Contracts

### Default headers for each request
```
  "Accept: "application/json"
```

For authorization, add
```
  "Authorization": "Bearer jwt_token"
```
Replace **jwt_token** with an actual token

If response code is **not** `200`, error object is returned:

```json
  {
    "type": 404,
    "title": "string",
    "details": "string"
  }
```

---
**`GET /api/v1/offers/{id}`**

Code 200
```json
  {
    "id": 0,
    "name": "string",
    "address": "string",
    "creator_email": "string",
    "description": "string",
    "rating": 0.0,
    "price": 0.00
  }
```

---
**`POST /api/v1/offers`**

Body
```json
  {
    "name": "string",
    "address": "string",
    "description": "string",
    "rating": 0.0,
    "price": 0.00
  }
```

Code 201
```json
  {
    "id": 0,
    "name": "string",
    "address": "string",
    "creator_email": 0,
    "description": "string",
    "rating": 0.0,
    "price": 0.00
  }
```
---
**`GET /api/v1/offers`**

Body
```json
{
  "count": 10,
  "offset": 0
}
```

Code 200
```json
  {
    "offers": [
      {
        "id": 0,
        "name": "string",
        "address": "string",
        "creator_email": 0,
        "description": "string",
        "rating": 0.0,
        "price": 0.00
      }
    ]
  }
```

---
**`POST /api/v1/users/register`**

Body
```json
{
  "email": "string",
  "password": "string"
}
```

Code 201
```json
{
  "token": "string"
}
```

---

**`POST /api/v1/users/login`**

Body
```json
{
  "email": "string",
  "password": "string"
}
```

Code 200
```json
{
  "token": "string"
}
```