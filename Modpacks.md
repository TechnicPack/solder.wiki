### Create a modpack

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