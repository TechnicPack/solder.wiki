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

### Browse all releases that belong to a package

Request
```http
GET /api/packages/{package_id}/releases HTTP/1.1
Authentication: Bearer some-token
```

Response
```http
HTTP/1.1 200 OK

    [
        {
            "id": 1,
            "package_id": 1,
            "version": "7.1.22",
            "md5": "c18d9c4e25f2d3faef3f2bc998068861",
            "url": "https://s3-us-west-1.amazonaws.com/solder/mods/buildcraft/buildcraft-7.1.22.zip"
        },
        {
            "id": 2,
            "package_id": 1,
            "version": "7.1.23",
            "md5": "23ab5e2c34f62c1029bc14867185fe3",
            "url": "https://s3-us-west-1.amazonaws.com/solder/mods/buildcraft/buildcraft-7.1.23.zip"
        },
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