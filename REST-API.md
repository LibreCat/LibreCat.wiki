LibreCat exposes an internal REST api for CRUD processes.

# Configuration

Before using this api one needs to configure an autorization header. In your `config/catmandu.local.yml` set the token_secret (add some random string or import some string from https://onlinerandomtools.com/generate-random-string):

```yaml
api:
  v1:
    token_secret: CHANGEME
```

Afterwards, to generate the actual `Authorization` header run the following command:

```
$ bin/librecat token encode
```

and use the result as an Autorization header in all your requests.

# Endpoint

The endpoint of the api is `/api/v1`.