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
  * There are a small number of exceptions for linting, for which it is permissible to use the special comment `# noqa`. (See [`psyacc/__init__.py`](../blob/main/psyacc/__init__.py), for example.)

## Issues and pull requests

* As soon as you identify an issue in the code, [open a GitHub Issue](https://github.com/MetOffice/psyacc/issues/new/choose) for it.
* All Pull Requests (PRs) must be associated with an Issue, i.e., you can think of an Issue like a ticket.
* If an Issue doesn't exist for your change then create a new one.
* When you want to start work on addressing an issue, the recommended practice is as follows:
 1. Make sure your local copy is up to date: `git checkout main && git pull`.
 2. Create a branch off of `main` which starts with the issue number followed by a meaningful name, e.g., `99_red_balloons`.
 3. Make changes locally, committing them as you go with meaningful commit messages, preferably prepended with the issue number, e.g., `#99: Add support for red balloons.".
 4. Run tests locally to check things are working as you expect (`make test`).
 5. Check that the code coverage hasn't been impacted (`make coverage`).
 6. If this is your first contribution, be sure to add yourself to the [contributors list](../blob/main/CONTRIBUTORS.md) so that you get recognition for your work.
 7. Once you are happy with your changes, push them to GitHub. For the branch name above, this could be done with `git push -u origin 99_red_balloons`.
 8. A URL suggestion should pop up, which you can use to open the PR. Alternatively, you can [do this manually](https://github.com/MetOffice/psyacc/compare).
 9. While creating the PR, start the main text box with `Closes #<issue number>.`, so that the issue will automatically get closed when the PR is merged. Fill the rest of the text box with useful information about your changes.
 10. In the right-hand panel, assign a colleague to review the changes, put yourself as assignee, and add any relevant labels.
 11. Once the review process has completed, the reviewer should approve the PR and leave the assignee to merge the PR.
 12. `Create merge commit` is the preferred method.
 13. It is also good practice to click the purple `Delete branch` button once the PR has been merged, to avoid having stale branches lying around.