### Browse all modpacks

Request
```http
GET /api/modpacks HTTP/1.1
Authentication: Bearer some-token
```

Response
```http
HTTP/1.1 200 OK

    [
        {
            "id": 1,
            "name": "Attack of the B-Team",
            "slug": "attack-of-the-bteam",
            "status": "public",
        },
        {
            "id": 2,
            "name": "Hexxit",
            "slug": "hexxit",
            "status": "public",
        }
    ]
``` 


### Add a modpack

Request
```http
POST /api/modpacks HTTP/1.1
Authentication: Bearer some-token

    {
        "name": "Attack of the B-Team",
        "slug": "attack-of-the-bteam",
        "status": "public",
    }
```

Response
```http
HTTP/1.1 200 OK

    {
        "id": 1,
        "name": "Attack of the B-Team",
        "slug": "attack-of-the-bteam",
        "status": "public",
    }
``` 

### Upload a modpack icon

```http
PUT /api/modpacks/{modpack_id}/icon HTTP/1.1
Authorization: Bearer AUTH_TOKEN
Content-Length: CONTENT_LENGTH
Content-Type: image/png

BINARY_FILE_DATA
```


Response
```http
HTTP/1.1 200 OK

    {
        "id": 1,
        "name": "Attack of the B-Team",
        "slug": "attack-of-the-bteam",
        "status": "public",
    }
``` 