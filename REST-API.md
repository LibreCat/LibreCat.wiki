LibreCat exposes an internal REST api for CRUD processes.

# Configuration

Before using this api one needs to configure an autorization header. In your `config/catmandu.local.yml` set the token_secret (add some random string or import some string from https://onlinerandomtools.com/generate-random-string):

```yaml
json_api_v1:
  token_secret: blablablablablabla

  #ip ranges that can access the json api
  #note that it is better to restrict access in the proxy server or in a firewall
  ip_range:
    - 127.0.0.0/16
    - 10.0.0.0/16
```

Afterwards, to generate the actual `Authorization` header run the following command:

```
$ bin/librecat token encode
eyJhbGciOiJIUzUxMiJ9.e30.fcd2bqHkWn_ku_NU8moorb1wJ877-tCiYEVb6gQCs585Z4OKq_utm1DeF5uFX6pdFXp6V6m6u3kClf8qgJhOEw
```

and use the result as an Autorization header in all your requests:

```
Autorization: Bearer eyJhbGciOiJIUzUxMiJ9.e30.fcd2bqHkWn_ku_NU8moorb1wJ877-tCiYEVb6gQCs585Z4OKq_utm1DeF5uFX6pdFXp6V6m6u3kClf8qgJhOEw
```

# Endpoint

- The endpoint of the api is `/api/v1`.
- All requests sound send a HTTP header `Accept: application/vnd.api+json`

# Routes

### /publication

#### Get a JSON record of a publication

```
GET /api/v1/publication/{ID}
```

### /project

#### Get a JSON record of a project

```
GET /api/v1/project/{ID}
```

### /department

#### Get a JSON record of a publication

```
GET /api/v1/department/{ID}
```

### /user

#### Get a JSON record of a publication

```
GET /api/v1/user/{ID}
```

See: https://jsonapi.org/format/#crud-creating