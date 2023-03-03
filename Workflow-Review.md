### Text Editors
* [VS Code](https://code.visualstudio.com/)
  * [Git History](https://marketplace.visualstudio.com/items?itemName=donjayamanne.githistory)
  * [Git Lens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens)
* [PHP Storm](https://www.jetbrains.com/phpstorm/download/)
  * [Git Tool Box](https://plugins.jetbrains.com/plugin/7499-gittoolbox)
  * [Built in options](https://www.jetbrains.com/help/phpstorm/using-git-integration.html)

### Starting a new repo

1. Log in to the GUW accounting GitHub account. [Creds](https://getuwiredinc.teamwork.com/#/notebooks/67876/)
2. Click the "new" button to create a new repo.
3. Name the repo
4. Set it to private
5. Add a 'readme'
6. Add a git ignore
    * Choose the applicable template.
7. Once created
    * Go to settings
    * Manage Access
    * Add yourself and anyone else that will be working in the repo.
8. Log out of the GUW Account
9. Log in as your user
10. Check your email for the repo request and accept
11. Navigate to the newly created repo
12. Click the button and copy the URL in the HTTPS tab.
13. Clone the repo
    * **[Option 1]**
      * Open VS Code, from the start screen click "clone repository"
      * Paste your repo URL
      * Select the directory you want the repo cloned in or create a new directory.
    * **[Option 2]**
      * On your computer
      * Open the command line
      * Navigate to the project directory (or create a new one if needed).
      * Type 'git clone [PASTE YOUR REPO URL]' _(Note: you can move the '.git' file to a different directory if you cloned it in the wrong spot initially.)_
    * At this point, you can make your first push up to GitHub.

 ### Joining an existing repo

1. Make sure you've been added to the repo
1. Log in as your user
1. Check your email for the repo request and accept
1. Navigate to the repo
1. Click the button and copy the URL in the HTTPS tab.
1. Clone the repo
    **[Option 1]**
      * Open VS Code, from the start screen
      * Click "clone repository"
      * Paste your repo URL
      * Select the directory you want the repo cloned in or create a new directory.
     **[Option 2]**
       * On your computer
       * Open the command line
       * Navigate to the project directory (or create a new one if needed).
       * Type 'git clone [PASTE YOUR REPO URL]' _(Note: you can move the '.git' file to a different directory if you cloned it in the wrong spot initially.)_
1. At this point, you can make your first push up to GitHub.

### Day to day process

* Starting a new branch
* Always start from the master/main branch
* Always rebase and or pull/rebase
* Create a new branch by clicking the branch name in the bottom left corner (VS Code)
* Don't include master or main in your branch name.
* Try to be descriptive in the branch name. (better to have a longer name that's descriptive than a short generic name).
* Push changes frequently. (At a minimum at the end of the day)
* Continuing work on an existing branch
* Always rebase prior to starting for the day.
* Push changes frequently. (At a minimum at the end of the day)

### Branches

Branch Management
* Merging
* Deleting
* Communication
* Conflicts
  * Backward Merge
    * Merging Master into your branch.
  * Rebase
    * Ensure your local copy is up to date prior to creating a new branch.
  * Critical thinking
    * Is it easier to create a new branch and manually move your changes over?
* Git Ignore

Create Merge Branch Conflicts to work through.