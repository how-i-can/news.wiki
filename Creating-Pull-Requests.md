A pull request (PR) notifies the team that your feature/fix has been completed and is ready for integration within the larger code base.  

After completing a feature, the developer working on a feature instantiates a new pull request (PR). Another team member performs a *code review* before requesting changes or accepting the pull request. 

Generally, this process occurs in three steps:
1. Push your code to Github
2. Create a pull request (PR)
3. Add reviewers to the PR
4. Add a test plan to the PR using a comment

*** 

###  Push your code to Github

Before initiating your pull request, you must first push the branch with your updated code to github.

From your GitBash or terminal command line, navigate to the code's directory and enter:

`git push -u origin <name-of-branch>`

**Note:** your branch name should follow the naming convention: *myUserName/issue-or-feature*

### Create a Pull Request

1. On Github navigate to the main page of the repository

2. In the "Branch" menu, choose the branch that contains your commits

3. To the right of the Branch menu, click **New pull request**

4. Use the *base* branch dropdown menu to select the branch you'd like to merge changes into, then use the compare branch drop-down menu to choose the topic branch you made your changes in

5. Type a title and description for your pull request.  
   * The title of the PR should match the title of the User Story in Trello

6. To create a pull request that is ready for review, click **Create Pull Requests**

[See Github Help for more information](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request) on creating a pull request

### Add Reviewers to a Pull Request

After your pull request is created, add at least one reviewer to your code request on Github using the steps below:

1. Navigate to Github the [news repository pull request](https://github.com/how-i-can/news/pulls) page. 

2. Click the newly created pull request

3. Navigate to **Reviewers** in the right sidebar

4. Select one or more team members by clicking the **Request** button next to their username.

[See Github Help for more information](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/requesting-a-pull-request-review) on adding a reviewer to your pull request


### Add the Test Plan to the Pull Request

Test plans help the reviewer have a clear picture on how a change should behave.  Without a test plan, the code reviewer would not know what the expected functionality of updated code is. Add a comment to the pull request  using the steps below:

1. Navigate to Github the [news repository pull request](https://github.com/how-i-can/news/pulls) page. 

2. Click the newly created pull request

3. Add a comment to the pull request with the test plan.  Here is a sample comment:
   * Test Plan <br>
   Enter text in search. Results should appear. <br>
   Press x button. Text should clear. Results should reset.


Up Next: [Performing a Code Review](https://github.com/how-i-can/news/wiki/Code-Reviews)