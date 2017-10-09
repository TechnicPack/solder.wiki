### Create a package

Request
```http
POST /api/packages HTTP/1.1
Authentication: Bearer some-token

    {
        "name": "Buildcraft",
        "slug": "buildcraft",
    }
```

Response
```http
HTTP/1.1 200 OK

    {
        "id": 1,
        "name": "Buildcraft",
        "slug": "buildcraft",
    }
``` 