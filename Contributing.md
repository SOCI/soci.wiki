SOCI development workflow is based on [git-flow branching model](https://github.com/SOCI/soci/issues/18).

1. Requirements:
  * Install git-flow extensions 
    * from original implementation at [nvie/gitflow](https://github.com/nvie/gitflow)
    * or forks: [petervanderdoes/gitflow](https://github.com/petervanderdoes/gitflow/) in Shell [htgoebel/gitflow](https://github.com/htgoebel/gitflow/) in Python)


1. Fork the repository.  Then, run:
```shell
git clone git@github.com:<username>/soci.git
cd soci
```
1. Enable your clone with the git-flow:
```shell
git flow init -d
```

1. Create a feature branch (aka topic branch):
```shell
git flow feature start <your feature>
```
**Please remember:**
  * All new work (new features, non-emergency bug fixes) must be done in a new feature branch.
  * Give your feature branches sensible names. If you’re working on a ticket, use the ticket number as the feature branch name (e.g. ```feature/issue-1234```).

1. Then, do work and commit your changes.
```shell
git flow feature publish <your feature>
```

1. When done, open a pull request to your feature branch.