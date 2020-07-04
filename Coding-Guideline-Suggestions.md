First suggestion for coding guidlines: 

Codestyle conforms to [PEP-8 Official Python Style Guide](https://www.python.org/dev/peps/pep-0008/). 
Methods that are part of a module API or part of another type of contract will, or methods that have a high complexity will be documented using docstrings and ideally, type annotations. 
Code will be checked by linters to find errors early. ([Pylint](https://www.pylint.org/), [MyPy](http://mypy-lang.org/))
Commits will be reviewed by at least one other contributer before merging and, a merge will only be feasible if all existing tests pass. (Assuming we write tests). 
There will be a dedicated file for global application configuration, where all configuration will be in. 
"Pythonic" Design patterns will be used to the best of the knowledge. 

Defined APIs (also internal, like the public methods a module provides to another) will not be changed, only extended, except if absolutely neccessary and with the okay of the whole development team. 

In the development process all developers and their opinion are to be respected equally, irrespective of their position, general experience and relation or position in this project. The only exception is, if a developer can prove to reasonable satisfaction that he has a more extensive knowledge regarding the issue. 

For Commits and Pull Requests, we should make sure that branches for features and bugs should begin with a hashtag followed by the issue number, as well as all commits regarding this issue. Recommended Structure for branches:

<feature/bugfix>/<issuenumber>-<descriptive-text-in-snakecase>
For example: 
```
feature/#3-added-text-to-speech-support

bugfix/#25-removed-error-where-bot-becomes-skynet
```
For commits the only requirement is, that the message begins with the issue number and a colon. 
For example:
```
"#3: Did some stuff" 

"#25: Hope this stuff works now" 
```

After each push and each creation of a PR three checks are run
1. pylint on all non-test-files
2. mypy on all files
3. pytest on all tests

If any of these fails, meaning any test fails or pylint or mypy find an error, then the PR is prevented until this is fixed. 