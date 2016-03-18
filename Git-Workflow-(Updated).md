# Git Workflow

## The Main Branches
The two main branches are:

1. `develop`: The main branch we'll be using. When you want to make a new feature, branch off of this. Never commit directly to this.

## Workflow Steps
When developing you'll be using feature branches. This is the workflow you'll be using:

1. `git checkout develop` to switch you to the develop branch.
2. `git pull origin` to ensure your local repo is up to date with Github.
3. `git checkout -b branch-name` will create a new branch off of develop with the name "branch-name"
4. Write some code and commit it.
5. `git push -u origin branch-name` will push your local branch to Github.
6. [Create a pull request](https://help.github.com/articles/creating-a-pull-request/).
7. Your team lead will comment on your pull request.
8. If there is anything you need to change then make those changes locally and commit them (otherwise skip to step 11).
9. `git push origin branch-name` will push your local changes to Github (we leave out `-u` since your local branch already exists on Github).
10. Repeat steps 7-9 until your team lead says your work is ready to merge.
11. `git fetch` and then `git merge origin/develop` will bring your branch up-to-date with any changes made on the develop branch since you started.
12. Fix any merge errors
13. `git push origin branch-name` to push you local changes to Github
14. Click the "Merge Pull Request" button to push your code into the develop branch


## Commits
Each commit should reflect a small, isolated change. Avoid having one commit cover an entire feature. For example, if the feature you're working on is user registration you might have the following commits:

1. Added HTML for registration page.
2. Styled registration page.
3. Created API for registering new user.
4. Added Angular controller to handle user registration.

# Working with a partner on branches
Let's say there are two people X and Y working together on a feature branch. Here's what their process would look like to start the new branch:

1. X and Y both make sure they're up to date with Github using `git checkout develop` and then `git pull`
2. X then creates a new feature branch using `git checkout -b branch-name`
3. X pushes the branch to Github using `git push -u origin branch-name`
4. Y gets the new branch info using `git fetch` and then checkouts out the branch with `git checkout -b branch-name origin/branch-name`

Now that they have a shared branch here's how they work on it together:

1. X makes some changes to files.
2. X adds those files using `git add file-name`
3. X commits those files with `git commit -m 'commit messages goes here'`
4. X pushes their changes to Github with `git push origin branch-name`
5. Y gets X's updates with `git pull` and resolves any merge issues (see [here](https://help.github.com/articles/resolving-a-merge-conflict-from-the-command-line/) for help on how to do that)

# Using Forks
[The Github Guide](https://help.github.com/articles/fork-a-repo/)