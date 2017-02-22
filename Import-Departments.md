# YAML Import
Departments in LibreCat are organized as a tree in de database. To import departments via the command line one needs
to create YAML records which contain the following fields:

* *_id* : the identifier of the department
* *name* : a short name for the department
* *display* : a long display name for the department
* *layer* : the depth in the tree this department is situated (e.g. layer 1 = top level ; layer 2 = one level deeper)
* *tree* : a list of parent departments

An example of such a YAML file is:

```(YAML)
---
_id: KR73
name: Recruitment office
display: Recruitment office (KR73)
layer: 2
tree:
- _id: GUK
...
```

The 'Recruitment office' is part of the 'GUK' entity in this institution. A YAML file with one or more department entries
can be imported into LibreCat with the command:

```(bash)
$ bin/librecat department add /tmp/department.yml
```

# Tree import
An alternative method is to to create the directory tree by hand using a special tree YAML file which looks like this:

```(YAML)
# Tree.yml
---
tree:
  GUK:
    name: Global Campus Korea
    display: Global Campus Korea (GUK)
    tree:
      KR01:
        name: Department of Environmental Technology, Food Technology and Molecular Biotechnology
        display: Department of Environmental Technology, Food Technology and Molecular Biotechnology (KR01)
      KR71:
        name: Admissions and enrollment office
        display: Admissions and enrollment office (KR71)
      KR73:
        name: Recruitment office
        display: Recruitment office (KR73)
...
```

A `tree` node defined a department tree with one ore more department identifiers. Each department identifier should have a `name` and `display` field and optionally an sub-`tree`.

The YAML format above can be imported into the LibreCat database using the `tree` command:

```(bash)
$ bin/librecat department tree /tmp/tree.yml
```

# Tree display

To display the department tree in the public web interface the `bin/librecat generate` command needs to be executed:

```(bash)
$ bin/librecat generate departments
```

This will calculate for all the departments the number of attached publications and generate a status `views/departments/nodes.tt` pages. This is a script you might want to run several times a day using a crontab script.

See, `etc/librecat.crond` for an example crontab script.

# Tree display sorting

The sorting of the departments in the tree display is by field field `name`. What is displayed in the LibreCat application is the field `display`. To change the ordering of departments, the `name` field can be changed to give it a higher sorting ranking. E.g, in the example below `Department B` will end up higher in the department tree than `Department A` (because `AAA` is before `ZZZ`):

```(yaml)
---
_id: 123
name: ZZZ - Department A
display: Department A
...
_id: 456
name: AAA - Department B
display: Department B
...
````
