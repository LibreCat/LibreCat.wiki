# Introduction

  This is the LibreCat cookbook it includes some nifty tricks you can do with the command line interface of LibreCat (and sometimes Catmandu)

## Start Catmandu without having it's executable on the `PATH`

  Sometimes it is desired to use Catmandu on the command line, even if there is no executable on the `PATH` or the path to the executable isn't known. This might be the case if `cpanm` doesn't leads to an installation where wrapper scripts aren't copied to a directory that isn't searched for executables. [Mac Ports](https://www.macports.org/) based `cpanm` has this behaviour. Then you need to call perl, load the right module and pass a method call, like:
```
perl -MCatmandu::CLI -e "Catmandu::CLI->run()"
```

After this you can pass arguments. If you use long arguments (like `--host`) make sure you have an space ` ` between the argument name ant it's contents, not a equal sign `=`.