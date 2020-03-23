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
eyJhbGciOiJIUzUxMiJ9.e30.fcd2bqHkWn_ku_NU8moorb1wJ877-tCiYEVb6gQCs585Z4OKq_utm1DeF5uFX6pdFXp6V6m6u3kClf8qgJhOEw
```

and use the result as an Autorization header in all your requests:

````
Autorization: Bearer eyJhbGciOiJIUzUxMiJ9.e30.fcd2bqHkWn_ku_NU8moorb1wJ877-tCiYEVb6gQCs585Z4OKq_utm1DeF5uFX6pdFXp6V6m6u3kClf8qgJhOEw
```

# Endpoint

The endpoint of the api is `/api/v1`.

# Documentation

See: https://jsonapi.org/format/#crud-creating