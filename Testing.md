Every new code contribution should be accompanied by tests. This document describes how to write tests for this piece of software.

The structure of the test suite follows the structure of the software:

```bash
$ tree t/
t
├── lib
│   └── TestHeader.pm
├── LibreCat
│   ├── Auth
│   │   ├── Bag.t
│   │   ├── LDAP.t
│   │   └── Multi.t
│   ├── Auth.t
│   ├── CLI.t
│   ├── Cmd
│   │   ├── award.t
│   │   ├── department.t
│   │   ├── project.t
│   ├── Cmd.t
│   ├── Validator.t
│   ├── Worker
│   │   ├── DataCite.t
│   │   ├── ImageResizer.t
│   │   └── Mailer.t
│   └── Worker.t
└── www
```

The directory `t/lib` contains all common testing utilities and testing functions. `t/LibreCat` is the home of all tests of LibreCat modules and `t/web` contains all Dancer tests.

Running the tests:

```bash
$ make test
```

To see the test coverage run:

```bash
$ make cover
```

If you'd like to test e.g. all the command line tools only:

```
$ prove -lr t/LibreCat/Cmd
```

If you are using **Carton** then use `carton exec prove` instead of `prove`.

# Fontend Testing

See: https://github.com/LibreCat/LibreCat-Frontend-Tests

# Links on Perl testing

- http://ovid.github.io/zen-of-test-suites/
- http://kablamo.org/slides-perl-testing/#/