# Contributing Guidelines for project members

This document describes the workflow for development used in projects under my5G initiative.

* [Development workflow](#dev)
* [Managing issues...](#issues)
* [Submitting Pull Requests...](#pr)
* [Merging Pull Requests...](#merge-pr)

## <a href="#dev"> </a> Development workflow

The diagram below show the basic flow developers need to follow when implementing new features or fixing a bug, inclusing steps to manage issues, requesting reviews and merging pull requests.




![Development Workflow](https://raw.githubusercontent.com/my5G/template/main/static/img/dev-workflow.svg)

## <a href="#issues"> </a> Managing issues

All repositories under my5G initiative have a `Development Board` used to manage issues. The issues are organized into columns in this board, depending on the different stages of the issue. The description of each column and how issues and pull requests move between then is provided bellow:

**Backlog**

All issues created are placed in this column. It represents a list of all the things to do in a project.


**Prioritized**

Usually there are more things to do than project members can produce, so it's important to prioritize the issues based on the urgency, relevancy and impact on the project. The issues that have higher priority are moved from Backlog to this column, so that developers that are looking for a new issue to work on, should always look at this column before Backlog.


**Development: In Progress**

When a developer starts working on an issue, he must move the issue to this column. 
The fixes or new features must be implemented in a different branch in developers local environment and then a Pull Request must be used to merge the changes. After the changes are done and pushed to the remote repository on Github, the developer must assign at least one reviewer to the Pull Request. The issue will be automatically moved to the column `Review`.


**Review**

After the review was requested, the reviewer must review the code and request changes if needed or approve the review. When the review is approved the issue is automatically moved to column `Ready to Merge`.

**Ready to Merge**

The issues in this column, were tested and reviewed. Now the maintainer of the repository must merge the PR related with this issue. After the PR is merged, the issue and the related PR are automatically marked as `Done`.  

**Done**

This column contains issues that were already implemented or closed. If an issue in the column is reopened, then it's automatically moved to `Backlog`. 

## <a href="#pr"></a> Submitting Pull Requests

* Pull Requests must target `develop` branch.
* If applicable, new and updated documentation must be provided.
* Pull requests need to be reviewed before being able to be merged.
* Pull requests must succeed in the CI workflow before being able to be merged.
* Use comprehensive messages in Pull Requests.

## <a href="#merge-pr"> </a> Merging Pull Requests

* The maintainer is responsible for merging changes from PR into `develop` branch
* To integrate changes into `master`, the maintainer must creating a new release from `develop` and then integrate it into `master`
* Due to urgency, Hotfixes can be integrate into `master` without going into `develop`, but they need to be integrate into `develop` later.

![Git Workflow](https://raw.githubusercontent.com/my5G/template/main/static/img/git-workflow.png)


You can also refer to the [Contributing Guidelines for community members](https://raw.githubusercontent.com/my5G/template/CONTRIBUTING.md).