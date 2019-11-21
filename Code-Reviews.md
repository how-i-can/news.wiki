# Performing a Code Review

All developers should ideally perform at least one code review, but any team member is welcomed to do so.  Code reviews are conducted through [Github pull requests](https://github.com/how-i-can/news/wiki/Creating-Pull-Requests). You may be requested to perform a code review by being added as a reviewer to a pull request (PR).  Alternatively, you can opt to review an open PR.

Overall steps in a code review include: 

1. Identify the name of the branch being reviewed
2. Pull the latest version of the code base to your local computer
3. Test the code to ensure all of the acceptance criteria as stated in the user story (in Trello) is met <!--ADD LINK TO CREATION OF A CARD-->
4. Locate the pull request (PR) on Github and leave relevant feedback
5. If all of the acceptance criteria is met, approve the pull request and merge it into the main branch
   * If there are multiple reviewers, ensure the code has also been approved by the other reviewers.

*** 

## Identifying the name of the branch being reviewed

You can find the name of the branch with the code from the open PR in Github.

* Navigate to Github the [news repository pull request](https://github.com/how-i-can/news/pulls) page. 
* Select the PR you are reviewing from the list
* The name of the branch you are reviewing is just beneath title of the PR
  * "`name-of-user` wants to merge x commit into master form `branch-name`"
  * The branch name can be copied by clicking the clipboard icon to the right of its name.

## Pulling Code for Review to your Local System

* Pull the latest version of the code to your local system by typing the following command in Git Bash:
   * `git pull origin`
* Checkout the branch being reviewed
   * `git checkout -b <branch-name>`

## Testing Acceptance Criteria

* Open the user story in Trello related to the feature you are reviewing
* Run the code <!--Link to instructions on how to get the code up and running-->
* Ensure the acceptance criteria on the Trello card is met

## Leaving Feedback on a PR

After you have tested the acceptance criteria, leave your feedback on the Github PR.

* Navigate to Github the [news repository pull request](https://github.com/how-i-can/news/pulls) page. 
* Select the PR you are reviewing from the list
* Leave your feedback as a comment


## Merging a PR

* If all of the acceptance criteria is met, approve the pull request by merging it into the main branch.


[See Github Help for more information](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/merging-a-pull-request) on merging a pull request


