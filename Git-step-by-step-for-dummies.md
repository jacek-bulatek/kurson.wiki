1. Download repo (this step needs to be done only once):

`$ git clone git@github.com:jacek-bulatek/kurson.git`

2. After double-check to which task you're assigned create local branch:

`$ git checkout -b dev-<your_github_username>-<github_task_number>`

3. Go to github.com/jacek-bulatek/kurson/ to "Projects" tab and move your task from TODO to In Progress

3a. Make changes in code adequate to your task's description.

4. If you forgot meantime which files you have changed check it out - otherwise go to step 4a:

`$ git status`

4a. Add changed files to commit:

`$ git add <PATH/TO/CHANGED.FILE>`

5. Commit those changes:

`$ git commit -m "[<github-task-id>] <github-task-name>"    (or simple 'git commit' and edit commit message in default editor)`

6. Push your commit to active Sprint branch

`$ git push origin dev-<your-github-username>-<github-task-id>`

7. Go to github.com/jacek-bulatek/kurson/ and create a pull request (checkout of protected-Sprint01 branch and trying merging commit wont work since this branch is protected).

8. Add reviewers to your code and ask them nicely to review your code.

8a. Go to github.com/jacek-bulatek/kurson/ to tab "Projects" and move your task from "In Progress" to "Under Review". (you can now work on other tasks if nothing blocks you)

9. If review passed, reviewer will merge your branch, and your task is done, congrats! Otherwise go to step 9a :(

9a. Considering comments made by reviewers to your code make amends, and add changed files to commit like in step 4a.

10. Update your commit by these changes:

`$ git commit --amend   (default editor will open to give you chance to change commit message if necessary)`

11. Ask reviewers to look up your brand new code and go back to step 9. 