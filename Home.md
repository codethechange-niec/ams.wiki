Instructions for making a code change

Working on your first Pull Request? You can learn how from this free series: How to Contribute to an Open Source Project on GitHub.

Note: If your change involves more than around 500 lines of code, we recommend first creating a short design doc and sending it to the oppia-dev@googlegroups.com for feedback before writing any code. This helps avoid duplication of effort, and allows us to offer advice and suggestions on the implementation approach.

To make code changes, please follow the following instructions carefully! Otherwise, your code review may be delayed.

    Before coding anything, choose a descriptive branch name that is lowercase and hyphen-separated, e.g. fuzzy-rules, and create a new branch with this name, starting from 'develop'. (Also, make sure that your branch name doesn't start with release.)

    You can do all this by running:

      git fetch upstream
      git checkout develop
      git merge upstream/develop
      git checkout -b your-branch-name

    Make commit(s) locally to your feature branch. Each commit should be self-contained and 