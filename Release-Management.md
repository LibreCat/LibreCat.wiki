# Release Management

## Current release manager

@phochste

## Introduction

This document describes the necessary steps for releasing a new version of the LibreCat software.

As described in [[Contributing]] all development happens in separate branches which get merged into the `dev` branch as soon as a feature has been completed or a bug has been fixed.

At a certain point of time the release manager decides, by means of his own wisdom, to release a new version.

## Required steps

1. Make sure that all tests pass on the `dev` branch: [![Build Status](https://travis-ci.org/LibreCat/LibreCat.svg?branch=dev)](https://travis-ci.org/LibreCat/LibreCat)

2. Make sure that new feature and fixed bugs are covered by tests on dev branch: [![Coverage Status](https://coveralls.io/repos/github/LibreCat/LibreCat/badge.svg?branch=dev)](https://coveralls.io/github/LibreCat/LibreCat?branch=dev)

3. Execute the following git commands:

```
$ git checkout master
$ git pull
$ git merge dev
```

There should not be any merge conflicts. If this happens anyway, resolve them and doublecheck this again by running the tests.

4. Add notes to the Changes file. (To see the changes run `git diff master` from the `dev` branch.)
   Manually change the {{$NEXT}} and {{$DATE}}

5. Add the next version number to the file `public/version.txt`

6. Run the git commands:

```
$ git add Changes public/version.txt
$ git commit -a -m"bump version"
$ git push
```

7. Wait for [[Travis | https://travis-ci.org/LibreCat/LibreCat]] to report a succesfull build

8. Create a new tag

```
$ git tag -m"version 2.x.x" 2.x.x

(
# Additionally, in case of an major release choose a cute cat {name} and run
$ git tag -m"major release {name}" {name}
)

$ git push --tags origin master
```

9. Go the the [repository's release page](https://github.com/LibreCat/LibreCat/releases) and create a new release. Just insert the notes form the Changes file here.
At this point the release is done.

10. Finally, merge the `master` branch back into `dev`:

```
$ git checkout dev
$ git merge master
$ git push
```

11. Inform your network via email about the new release 

Congrats! You have released a new version.
