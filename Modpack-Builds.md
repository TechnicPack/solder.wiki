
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

### Add a modpack build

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

### Bundle a release

Request
```http
POST /api/builds/{build_id}/bundles HTTP/1.1
Authentication: Bearer {access-token}

    {
        "release_id": 1,
    }
```

Response
```http
HTTP/1.1 200 OK

    {
        "id": 1,
        "release_id": 1,
    }
``` 

### Edit a bundle

Request
```http
POST /api/builds/{build_id}/bundles/{bundle_id} HTTP/1.1
Authentication: Bearer {access-token}

    {
        "release_id": 2,
    }
```

Response
```http
HTTP/1.1 200 OK

    {
        "id": 1,
        "release_id": 2,
    }
``` 

