**We politely ask that all co-developers follow these guidelines.**

When there are many people helping to make a great piece of software like PHP-RBAC even better, it is good practice to have some structure regarding the way we do things to minimize potential confusion or chaos.

### Intro

**Note:** This is a work in progress. Until this document is complete, please know we have adopted the [gitflow](http://nvie.com/posts/a-successful-git-branching-model/) git branching model. Please refer to this document for further instructions for the time being.

**Note:** We will mention 'git' commands, but due to the many 'git' clients that exist we will not focus on any one specific 'git' client. To learn more about 'git' please refer to the 'git' documentation: [Official git Documentation](http://git-scm.com/documentation)

The following guide will explain the easiest way (hopefully) to get your environment ready to start creating the wunder code that will help make PHP-RBAC even better than it is today!

We will then map out the workflow ([gitflow](http://nvie.com/posts/a-successful-git-branching-model/)) that the PHP-RBAC project has adopted, and request that all co-developers follow the [gitflow](http://nvie.com/posts/a-successful-git-branching-model/) branching model while working on Pull Requests (bug fixes and enhancements).

You can find the Github Documentation here: [Official Github Documentation](https://help.github.com/)

### Getting Started

**Setup Your Environment**

1. Create a Github account: [Signing up for a new GitHub account](https://help.github.com/articles/signing-up-for-a-new-github-account/)
2. Set up git: [Set Up Git](https://help.github.com/articles/set-up-git/)
3. Fork our project repo: [Fork A Repo](https://help.github.com/articles/fork-a-repo/)
    * Our Project Repo's URL: **[https://github.com/OWASP/rbac](https://github.com/OWASP/rbac)**
4. Clone the repo you forked onto your local computer: [Cloning a repository](https://help.github.com/articles/cloning-a-repository/)
5. Brush up on git branching: [Git Branching - Branches in a Nutshell](http://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)

Now

**Typical Workflow**

* See '[gitflow](http://nvie.com/posts/a-successful-git-branching-model/)' for the official article, and be sure to check out our [Gitflow-Cheat-Sheet](https://github.com/OWASP/rbac/wiki/Gitflow-Cheat-Sheet).
* Use the 'develop' branch to create a new 'topic_branch'.
* Use your 'topic_branch' to work on a single issue.
* Once your 'topic_branch' has been tested and is complete you will need to create and send a **PR** (Pull Request): [Using pull requests](https://help.github.com/articles/using-pull-requests/).
    
    Be sure to point your PR to PHP-RBAC's 'develop' branch.

* Once your PR has been merged into the 'develop' branch you can then remove the temporary 'topic_branch, then do a fetch/rebase from PHP-RBAC's repo to ensure that your local repo is current.

**Gitflow:**

* Here's the skinny: 

    See '[gitflow](http://nvie.com/posts/a-successful-git-branching-model/)' for the official article, and be sure to check out our [Gitflow-Cheat-Sheet](https://github.com/OWASP/rbac/wiki/Gitflow-Cheat-Sheet).
