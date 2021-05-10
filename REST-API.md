LibreCat exposes an internal REST api for CRUD processes. This code is still **experimental** and subject to change.

# Configuration

Before using this api one needs to configure an authorization header. In your `config/catmandu.local.yml` set the token_secret (add some random string or import some string from https://onlinerandomtools.com/generate-random-string):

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
# This is an empty JWT payload token that can allows all the REST command on all models
$ cat /tmp/all.yml
---
{}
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

and use the result as an Authorization header in all your requests:

```
Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJkYXRlX2NyZWF0ZWQiOiIyMDIwLTA4LTI1VDExOjQzOjU4WiIsImRhdGVfdXBkYXRlZCI6IjIwMjAtMDgtMjVUMTE6NDM6NThaIiwiX2lkIjoiNDM2YTczNzAtZTZjOC0xMWVhLThiYTMtOTA2ZWU5OTQ0MjY0In0.8BN6QgMFxrfP0LDHpC1PKwpVgZJRo6-UwhJxqhvJGOmKq4hdzhjA2rd2of2HAK32Jg65dZoxQGFc8XbmuZoIdQ
```

E.g.

```
curl -H 'Authorization: Bearer eyJhbGciOiJIUzUxMiJ9.eyJkYXRlX2NyZWF0ZWQiOiIyMDIwLTA4LTI1VDExOjQzOjU4WiIsImRhdGVfdXBkYXRlZCI6IjIwMjAtMDgtMjVUMTE6NDM6NThaIiwiX2lkIjoiNDM2YTczNzAtZTZjOC0xMWVhLThiYTMtOTA2ZWU5OTQ0MjY0In0.8BN6QgMFxrfP0LDHpC1PKwpVgZJRo6-UwhJxqhvJGOmKq4hdzhjA2rd2of2HAK32Jg65dZoxQGFc8XbmuZoIdQ' http://localhost:5001/api/v1/publication/231231
```

# Restrict access

By changing the JWT payload one can limit the records that can be accesed:

- **action** [array] optional containing zero or more of "show", "create", "update", "index" or "patch"
     - *show* allows records to be displayed
     - *create* allows records to be added
     - *update* allows records to be updated
     - *index* allows records to be listed
     - *patch* allows single fields to be patched
- **model** [string] optional containing a limit on the single model that can be accessed
- **cql** [string] optional a selection of records in the model that can be accessed
- **exp** [integer] a Unix epoch time as maximum life time of a JWT token (e.g. use https://www.epochconverter.com/ to create this number)
- **nbf** [integer] a Unix epoch time as minimum time before the JWT is not valid
- **iss** [stringoruri] a string or uri that describes who issued the JWT payload (e.g. "einstein@library.institution.org")
- **sub** [stringoruri] a string or uri that describes for whom the JWT payload is created (e.g. "customer@department.institution.org")

Example JWT Yaml payload that allows all actions only in the publication with id=99 not before 2020-08-25 and not after 2025-08-25, the
iss and sub is medadata

```
---
action: 
    - show
    - create
    - update
    - index
    - patch
model: publication
cql: "id=99"
nbf: 1598357197
exp: 1756123597
iss: einstein@library.institution.org
sub: customer@department.institution.org
...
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