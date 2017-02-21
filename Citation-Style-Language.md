LibreCat ships with two approaches for displaying citation information. A simple one which displays citations via a template `views/citation.tt` and an more advanced approach by using a citation style language and the zotero style repository.

# Configuration

```yaml
# config/citation.yml

prefix:
  _citation:

engine: {none|csl}
template:
  template_path: views/citation.tt
csl:
  url: 'http://localhost:8085'
  default_style: chicago
    styles:
    apa: apa
    ama: american-medical-association
    chicago: chicago-fullnote-bibliography
    ieee: ieee
    mla: modern-language-association
```

# Using Citeproc as Docker image
You can integrate the CSL server as [Docker Image](https://hub.docker.com/r/citeac/citeproc-node/), **please note that this image will listen on port 8080 instead of the one that is stated in the documentation.** The sources of this image can be found on [GitHub](https://github.com/citeac/citeproc-node). There is also a test file provided.
## Testing
If you have setup the Docker image, you can use the test file from the [GitHub](https://github.com/citeac/citeproc-node) repository. This example assumes that you have `curl` installed.
```
curl -O https://raw.githubusercontent.com/citeac/citeproc-node/master/sampledata.json
curl --header "Content-type: application/json" \
  --data @sampledata.json -X POST \
  http://127.0.0.1:8085?responseformat=html\&style=modern-language-association
```
After that you should see a result. Otherwise refer to the [documentation](https://github.com/citeac/citeproc-node/blob/master/README.md) of the citeproc-node docker image.
# Using LibreCat to test 
You can also use LibreCat to test if it can communicate with the csl server. Given, that your local LibreCat installation listens to `http://127.0.0.1:5001` you can just use the live citation feature. This is also a good way to experiment with different styles. Just get an id of a publication from the web fontend or the command line and pass it to the `livecitation` endpoint. 
Examples:
* Style 'ama': `http://127.0.0.1:5001/livecitation?id=2737396&style=ama`
* Style 'ama' with debugging information: `http://127.0.0.1:5001/livecitation?id=2737396&style=ama&debug=1`
* Style 'american-fisheries-society': `http://127.0.0.1:5001/livecitation?id=2737396&style=american-fisheries-society`

The available styles are in [this](https://github.com/citation-style-language/styles) repository (without the `.csl` file name ending). 

# Invocation
Currently (at the time of this writing) the citations are generated in [LibreCat::App::Helper](https://github.com/LibreCat/LibreCat/blob/master/lib/LibreCat/App/Helper.pm#L426), during the import and by updates to a record. 


# Add a new style

Say you want to add a new style (in this example: Annals of Physics) to your application. This as easy as adding **one line** to your configuration file. Just add `{your-shortcut}: {zotero-name-of-the-style}` to your list of style at `config/citation.yml`. It then looks like this
```yaml
# config/citation.yml

prefix:
  _citation:

engine: {none|csl}
template:
  template_path: views/citation.tt
csl:
  url: 'http://localhost:8085'
  default_style: chicago
    styles:
    apa: apa
    ama: american-medical-association
    chicago: chicago-fullnote-bibliography
    ieee: ieee
    mla: modern-language-association
    aop: annals-of-physics
```

In the second step add your translation strings for `oap` in your `locale.xx.yml` (styles.aop).

Restart your webserver. That's it.
