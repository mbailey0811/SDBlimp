# SDBlimp
This is the repository for our Senior Design project, a blimp.

## Contribution Setup Guide
Follow these steps to begin working out of the GitHub:
1. You will need SSH keys. [This guide](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account) explains how to generate SSH key and how to add them to Github. Once you have your key added to your GitHub account, you are ready to start developing.
2. On the main repo page, click the green button that says Code, then click the SSH tab, then copy the link.
3. Open a terminal. Navigate to the folder where you want to have your repo.
   - `cd`: Moves you into a folder, ie `cd Downloads` will take me into the Downloads folder (assuming Downloads was a subfolder of the folder I was previously in)
   - `ls`: Lists the contents of the folder you're in
   - `mkdir`: Creates a new folder, ie I could do `mkdir newFolder` and then `cd newFolder` to create and then go into a new folder
4. Clone the repo using `git clone <link-copied-in-step-2>`. You should see a new subfolder called SDBlimp with an identical copy of the main branch of the repo.

## Development Workflow
1. Create a branch.
   - `git branch <new-branch-name>`: creates a new branch
   - `git checkout <branch-name>`: moves you to the branch `<branch-name>`
2. Make your changes on that branch.
   - `git pull`: pulls the latest changes on GitHub. Helpful to use every once in a while to make sure you're not working off a really old version of the repo
   - `git status`: shows you what branch you're on and how many changes you've made since the last commit
3. Add, commit, and push your changes (you can add multiple times before a commit, you can commit multiple times before a push).
   - `git add <filename>`: stages the changes you've made in <filename> for a commit
   - `git commit -m "message"`: creates a commit with all the changes you've added. the message should be descriptive, ie "Adding new control logic"
   - `git push`: pushes your commits to the remote. This means that they will be visible on your branch on GitHub, they will no longer just be on your computer
4. Create a pull request.
   - This is done on GitHub, not at the command line.
   - Include the relevant Jira issue in brackets in the PR title and in the task description, ie [SD-27].
5. Notify relevant reviewers to look at your PR.
   - This should include anyone who might be directly affected by your changes and also Megan B so she can merge it in

