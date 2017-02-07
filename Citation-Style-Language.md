LibreCat ships with two approaches for displaying citation information. A simple one which displays citations via a template `views/citation.tt` and an more advanced approach by using a citation style language and the zotero style repository.

# Configuration

```yaml
# config/citation.yml

prefix:
  _citation:

engine: {template|csl}
template:
  template_path: views/citation.tt
csl:
  url: 'http://localhost:8085'
  default_style: chicago
  styles:
    - modern-language-association
    - chicago
    - ...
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

# Invocation
