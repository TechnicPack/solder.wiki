### Add a bundle

Request
```http
POST /api/bundles HTTP/1.1
Authentication: Bearer some-token

    {
        "build_id": 1,
        "release_id": 1,
    }
```

Response
```http
HTTP/1.1 200 OK

    {
        "id": 1,
        "build_id": 1,
        "release_id": 1,
    }
``` 

### Edit a bundle

Request
```http
POST /api/bundles/{bundle_id} HTTP/1.1
Authentication: Bearer some-token

    {
        "build_id": 1,
        "release_id": 5,
    }
```

Response
```http
HTTP/1.1 200 OK

    {
        "id": 1,
        "build_id": 1,
        "release_id": 5,
    }
``` 