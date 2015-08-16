## Goal

Plint is a type-checking linter for Python that:

* identifies all misspelled, unimported, or non-existent names
  (i.e. of modules, functions, classes, and methods),
* without requiring ANY type annotations if the
  program being checked is a pure Python program
  (lacking any native functions implemented in C),
* that provides extremely clear and actionable error messages.

All other kinds of errors that the type checker can identify are nice to have, but they are not the primary focus.

## Motivation

Broken name references are the #1 most common silly error that breaks my Python programs. I can't even count the number of times I've misspelled a variable name, made an incomplete refactoring, or written error-handling code like the following...

```
try:
    ...
except:
    log(traceback.format_exc())
```

...without importing `traceback`.

## Project Status

This project is currently **pre-alpha** and under heavy development:

* Vast amounts of Python syntax is not yet supported.
* I have not tested the installation instructions in the README rigorously.
* I have not provided any usage instructions yet.
* No logo has been created yet.

I am not actively seeking volunteers to help at this time, but you may still [contact me] if you are interested in helping out.

[contact me]: http://dafoster.net/contact/

## About the Project Name

The project name "Plint" is derived from the architectural term "plinth", which is used as the support of an architectural foundation. Having code pass a linter successfully is a good initial test of its foundational strength. It also happens that "Plint" sounds like a <u>P</u>ython <u>lint</u>er.

## More Information

See additional pages to the sidebar on the top-right.