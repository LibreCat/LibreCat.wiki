To enable the [signposting protocol](http://signposting.org/) for the LibreCat system you have to go trough the following steps:

1. Install the module [Plack::Middleware::Signposting](https://metacpan.org/pod/Plack::Middleware::Signposting):

```
cpanm Plack::Middleware::Signposting
```
or add the line
```
requires 'Plack::Middleware::Signposting', '0.04';
```
to your cpanfile and run `carton install`.

2. Place the following the `signposting.fix` file in the `fixes` directory (or better place it in the `fixes` directory of you `layer`). This is an example file to get started.

```
# fixes/signposting.fix
do list(path: author, var: loop)
  if exists(loop.orcid)
    prepend(loop.orcid, 'https://orcid.org/')
    move_field(loop.orcid, tmp.$append)

    add_field(tmp.$append,author)
    move_field(tmp, r.$append)
  end
end

if exists(doi)
  prepend(doi, 'https://doi.org/')
  copy_field(doi,tmp.$append)
  add_field(tmp.$append, describedby)
  add_field(tmp.$append, 'application/vnd.citationstyles.csl+json')
  move_field(tmp, r.$append)

  copy_field(doi,tmp2.$append)
  add_field(tmp2.$append, identifier)
  move_field(tmp2, r.$append)
end

add_field(tmp3.$append, 'http://schema.org/ScholarlyArticle')
add_field(tmp3.$append, type)
move_field(tmp3, r.$append)

move_field(r, signs)
retain(signs)
```

3. Enable the singposting middleware in `bin/app.pl` (again better create your own `bin/app.pl` in your `layer`) in the `builder {...}` section of this file.

```perl
...
builder {
    ...
    enable 'Signposting::Catmandu',
        store => 'search',
        bag => 'publication',
        fix => 'fixes/signposting.fix', # better use absolute path to your fixes directory
        match_paths => ['publication/(\w+)/*', 'data/(\w+)/*'],
        ;
    ...

    $app;
};
...
```

