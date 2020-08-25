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
# This is a JWT payload token that can execute all the REST command on all record models
$ cat /tmp/all.yml
---{}
...
$ bin/librecat jwt_payload add /tmp/all.yml
---
_id: 436a7370-e6c8-11ea-8ba3-906ee9944264
date_created: 2020-08-25T11:43:58Z
date_updated: 2020-08-25T11:43:58Z
...
$ bin/librecat jwt_payload encode 436a7370-e6c8-11ea-8ba3-906ee9944264
eyJhbGciOiJIUzUxMiJ9.eyJkYXRlX2NyZWF0ZWQiOiIyMDIwLTA4LTI1VDExOjQzOjU4WiIsImRhdGVfdXBkYXRlZCI6IjIwMjAtMDgtMjVUMTE6NDM6NThaIiwiX2lkIjoiNDM2YTczNzAtZTZjOC0xMWVhLThiYTMtOTA2ZWU5OTQ0MjY0In0.8BN6QgMFxrfP0LDHpC1PKwpVgZJRo6-UwhJxqhvJGOmKq4hdzhjA2rd2of2HAK32Jg65dZoxQGFc8XbmuZoIdQ
```

and use the result as an Autorization header in all your requests:

```
Autorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJkYXRlX2NyZWF0ZWQiOiIyMDIwLTA4LTI1VDExOjQzOjU4WiIsImRhdGVfdXBkYXRlZCI6IjIwMjAtMDgtMjVUMTE6NDM6NThaIiwiX2lkIjoiNDM2YTczNzAtZTZjOC0xMWVhLThiYTMtOTA2ZWU5OTQ0MjY0In0.8BN6QgMFxrfP0LDHpC1PKwpVgZJRo6-UwhJxqhvJGOmKq4hdzhjA2rd2of2HAK32Jg65dZoxQGFc8XbmuZoIdQ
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