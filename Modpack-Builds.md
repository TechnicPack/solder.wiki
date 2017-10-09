
### Read a modpack build

Request
```http
GET /api/builds/{build_id} HTTP/1.1
Authentication: Bearer {access-token}
``` 

Response
```http
HTTP/1.1 200 OK

    {
        "id": 1,
        "modpack_id": 1,
        "version": "1.0.0",
        "status": "public"
    }
``` 

### Create a modpack build

Request
```http
POST /api/builds HTTP/1.1
Authentication: Bearer {access-token}

    {
        "modpack_id": 1,
        "version": "1.0.0",
        "status": "public"
    }
```

Response
```http
HTTP/1.1 200 OK

    {
        "id": 1,
        "modpack_id": 1,
        "version": "1.0.0",
        "status": "public"
    }
``` 
