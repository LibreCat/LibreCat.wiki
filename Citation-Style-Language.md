LibreCat ships with two approaches for displaying citation information. A simple one which displays citations via a template `views/citation.tt` and an more advanced approach by using a citation style language and the zotero style repository.

# Configuration

LibreCat ships with two 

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