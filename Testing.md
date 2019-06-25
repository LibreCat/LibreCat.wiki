Every new code contribution should be accompanied by tests. This document describes how to write tests for this piece of software.

The structure of the test suite follows the structure of the `lib` directory:

```bash
$ tree -L 1 ../LibreCat/t
../LibreCat/t
├── api
├── Catmandu
├── data2
├── data3
├── layer
├── LibreCat
├── LibreCat.t
├── Locale
├── Mojolicious
├── pod.t
├── records
├── Template
├── tmp
├── views.t
└── www
```

The directory `t/layer` contains test specific overrides of the default behaviour shipped with the software.


Running the tests:

```bash
$ make test
```

To see the overall test coverage run

```bash
$ make cover
```

or if you would like to test the coverage for one specific file run

```bash
$ make cover FILE=t/LibreCat/App.t
```

# Fontend Testing

See: https://github.com/LibreCat/LibreCat-Frontend-Tests

# Links on Perl testing

- http://ovid.github.io/zen-of-test-suites/
- http://kablamo.org/slides-perl-testing/#/