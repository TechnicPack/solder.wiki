### Browse all packages

Request
```http
GET /api/packages HTTP/1.1
Authentication: Bearer some-token
```

Response
```http
HTTP/1.1 200 OK

    [
        {
            "id": 1,
            "name": "Buildcraft",
            "slug": "buildcraft",
        },
        {
            "id": 2,
            "name": "Iron Tanks",
            "slug": "iron-tanks",
        }
    ]
``` 


### Read a package

Request
```http
GET /api/packages/{package_id} HTTP/1.1
Authentication: Bearer some-token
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

### Add a package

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