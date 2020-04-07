*These instructions are for developers who'd like to contribute code to improve the Code The Change platform.*

Thanks for your interest in improving the Code The Change platform! This page explains how to get set up, how to find something to work on, and how to make a code change.

First of all you need to select a issue from our [Issue Tracker](https://github.com/codethechange-niec/ams/issues) to work on or you can create your own issue describing what you want to achieve then you can ping developers of the project so that they can assign that issue to you. Then you can start working on that issue.

If you run into any problems along the way, please file an issue on our [issue tracker](https://github.com/codethechange-niec/ams/issues).

## Instructions for making a code change

**Working on your first Pull Request?** *You can learn how from this free series: [How to Contribute to an Open Source Project on GitHub](https://egghead.io/series/how-to-contribute-to-an-open-source-project-on-github).*

To make code changes, please follow the following instructions carefully! Otherwise, your code review may be delayed.

1. **Before coding anything, choose a descriptive branch name** that is lowercase and hyphen-separated, e.g. `fuzzy-rules`, and create a new branch with this name, starting from 'master'. (Also, make sure that your branch name doesn't start with `release`.) 

    You can do all this by running:

    ```
      git fetch upstream
      git checkout master
      git merge upstream/master
      git checkout -b your-branch-name
    ```

2. **Make commit(s) locally to your feature branch.** Each commit should be self-contained and have a descriptive commit message that helps other developers understand why the changes were made. However, **do not write "Fix #ISSUE_NUMBER"** (e.g. Fix #99999) in your commit messages, as this will cause Github to close the original issue automatically. You can rename your commit messages using `git commit --amend`.

    * To actually make the commit, run:

        ```
          git commit -a -m "{{YOUR COMMIT MESSAGE HERE}}"
        ```
    * **Note**: There is no maximum/minimum number of commits required in a PR. Just follow the instructions of the reviewer. Since we make a squash merge, there is no restriction on the number of commits you make but make sure that your commits are meaningful.

3. **Push changes to your GitHub fork.** 

    * **Before pushing**, make sure to check the following things, otherwise you will incur delays with the review process or the automated checks:

       * Use a tool like `git diff` or `meld` to check that the changes you've made are exactly what you want them to be, and that you haven't left in anything spurious.

       * Ensure that your code is fully covered by automated tests.

    * When you're ready to push, run:

        ```
          git push origin {{YOUR BRANCH NAME}}
        ```

      **Make sure to do this from the command line** (and not GitHub's Desktop client), since this also runs some important presubmit checks before your code gets uploaded to GitHub. If any of these checks fail, read the failure messages and fix the issues by making a new commit (see step 3), then **repeat the previous instructions** to retry the push. **Do not bypass these checks, since doing so will lead to delays in the review process.**

4. **When your feature is ready to merge, create a pull request.**
    * Go to your fork on GitHub, select your branch from the dropdown menu, and click "pull request". Ensure that the 'base' repository is the main ams repo and that the 'base' branch is 'master'. 
    * Following the guidance in the PR checklist, add a descriptive title explaining the purpose of the PR (e.g. "Fix issue #bugnum: add a warning when the user leaves a page in the middle of an exploration."). 
    * Fill out the rest of the PR checklist.
    * Click "Create pull request", then **immediately** check the "Files changed" tab on your PR on GitHub and read it carefully to make sure that the changes are correct (e.g., no missing newlines at the ends of files; no files left out by mistake). This is a good way to catch obvious errors that would otherwise lead to delays in the review process. If you find an error, you can either make additional commits to the same PR to fix it, or close the PR and submit a new one.
    * Request a review from the issue's "owner" (which can be found in a label on the issue) **and** also set them as the PR assignee. Make sure to assign a reviewer explicitly in both the Reviewers and Assignees fields. Also, leave a top-level comment on your PR saying "@{{reviewer}} PTAL", where {{reviewer}} is the GitHub username of your reviewer. ("PTAL" means "Please take a look".)
    * Then, wait for your code to get reviewed! 
       * While you're waiting, it's totally fine to start work on a new PR if you like. Just make sure to **checkout the master branch** and sync to HEAD before you check out a new branch, so that each of your feature branches is based off the main trunk.

5. #### **Address review comments until all reviewers give LGTM ('looks good to me').** 
    * When your reviewer has completed their review, they will reassign the PR back to you, at which point you should push updates, respond to **all** comments, and reassign it back to them. This continues until the reviewer gives LGTM, after which the PR is merged. Here is the procedure for responding to a review:
       * Merge master into your branch. If you run into conflicts, run the following commands to resolve them (**note:** replace new-branch-name with the name of your branch):

      ```
        git checkout new-branch-name
        git fetch upstream
        git merge upstream/master
        ...[fix the conflicts -- see https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line]...
        ...[make sure the tests pass before committing]...
        git commit -a
        git push origin new-branch-name
      ```
       * Make a new commit addressing the comments you agree with, and push it to the same branch. (Continue to use descriptive commit messages, or something like "Address review comments" if you're addressing many disparate review comments in the same commit.) **You do not need to close your PR and create a new one -- it's fine to push new commits to the existing PR.**
          * **Always make commits locally, and then push to GitHub.** Don't make changes using the online GitHub editor -- this bypasses lint/presubmit checks, and will cause the code on GitHub to diverge from the code on your machine.
          * **Never force-push changes to GitHub once reviews have started.** This will delay your review because it overwrites history on GitHub and makes the incremental changes harder to review. It may also lead to the PR being closed.
       * As you are making changes, track them by replying to each comment via the Files Changed tab, **choosing the "Start a review" option** for the first comment. Each reply should be either "Done" or a response explaining why the corresponding suggestion wasn't implemented. Also, please **do not** mark the comment as resolved, since this just makes it harder to actually read the comment thread. When you've responded to all comments, submit the review to add all your messages to the main thread. 
          * **Tip:** If a reviewer asks questions about the "why" behind something, consider proactively adding a clear comment above the relevant line in your code, since the fact that the reviewer had to ask suggests that at least one developer doesn't understand what is going on from the code alone. Otherwise, you'll probably get a follow-up review comment asking you to leave a code comment anyway :)
    * Once you've addressed everything, and would like the reviewer(s) to take another look:
       * Follow the instructions in Step 3 to test your changes locally before pushing.
       * Make the push, and then immediately check that the changes in the "Files Changed" tab are what you intend them to be.
       * **Important:** Make sure you've posted responses to **all** the review comments from the reviewer(s).
       * **Important:** In the conversation thread, **write a top-level comment** explicitly asking the reviewer(s) to take another look ("@XXX PTAL"), and assign them to the PR.

6. **Make sure all CI checks pass.** While waiting to get LGTM from reviewers, make sure that all the CI checks (Travis, CircleCI, etc.) pass, since otherwise you won't be able to merge your PR.
    * If all reviewers have given LGTM but you're still waiting for the CI checks to pass, make sure you're assigned to the PR, so that you can merge it once the CI checks are complete.

7. **Tidy up!** After the PR status has changed to "Merged", delete the feature branch from both your local clone and the GitHub repository:

     ```
       git branch -D new-branch-name
       git push origin --delete new-branch-name
     ```

8. **Celebrate.** Congratulations, you have contributed to Code The Change!

