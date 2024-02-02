# Requirements

## Copyright

All files must start with the following copyright statement:
```
# (C) Crown Copyright, Met Office. All rights reserved.
#
# This file is part of PSyACC and is released under the BSD 3-Clause license.
# See LICENSE in the root of the repository for full licensing details.
```

## Tests

* Every new feature must be tested. This is done by adding new tests within the `test` subdirectory, which uses Pytest. Run the test suite from the root level by running `make test`.
* As of time of writing, the repo has 100% code coverage, i.e., every line of code is covered in at least one test within the test suite. We should keep it that way. Check code coverage from the root level by running `make coverage` and then inspecting the output in the `htmlcov` subdirectory which is created, namely the `index.html` file.
  * There are a small number of exceptions for code coverage, for which it is permissible to use the special comment `# pragma: no cover`. (See [`psyacc/convert.py`](../blob/main/psyacc/convert.py), for example.)

## Formatting

* All code changes must be consistent with the formatting standards (linting) defined in the [flake8](https://flake8.pycqa.org/en/latest/) configuration file, `.flake8`.
  * Formatting can be tested form the root level by running `make lint`.
  * This check will happen automatically whenever you make a commit, provided you have installed the flake8 `pre-commit` by using the recommended `make install` recipe for installing PSyACC.
  * The `pre-commit` will also apply the [Black](https://black.readthedocs.io/en/stable/) formatter, so that the formatting is automatically made compliant. If Black needed to make changes then the commit will fail and you will need to rerun it on the formatted changes.
  * There are a small number of exceptions for linting, for which it is permissible to use the special comment `# noqa`. (See [`psyacc/__init__.py`](../blob/psyacc/__init__.py), for example.)