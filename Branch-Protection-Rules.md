# Branch Protection Rules

This document describes how to configure protected branches to integrate into development workflow used under my5G initiative repositories. These rules enforce the use of Pull Request, reviews and a succeeded CI workflow to integrate changes into protected branches. This practises mitigates the chances for inconsistent and undeployable code into protected branches, specially `master`.

* [Creating rules](#rules)

## Creating rules

![Creating branch protection rules](https://raw.githubusercontent.com/my5G/template/main/static/img/branch-protection-rules-1-1.png)

1. Click in `Settings`
2. Choose `Branches`
3. Click in `Add rule`

![Creating branch protection rules](https://raw.githubusercontent.com/my5G/template/main/static/img/branch-protection-rules-2.png)

1. Inform branch name (`develop`)
2. Check to require reviews on Pull Requests
3. Require review from code owner if it's specified
4. Requires CI workflow pipeline to succeed before being able to merge a pull request.
5. Requires a pull request is tested with the latest version of the target branch.

![Creating branch protection rules](https://raw.githubusercontent.com/my5G/template/main/static/img/branch-protection-rules-3-1.png)

1. Save the changes and repeat the same process for `master` branch.