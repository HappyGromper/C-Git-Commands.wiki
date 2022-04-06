
# Command List

### git initilize
`gitInit();` 
Initialize a repo in whatever directory the executable/c file is in.


### git initialize in the directory
`void gitInitDir (char *dir);`
Initialize git repository in a specific directory.
@param directory: the specific directory you want to initialize a repo in.


### git clone
`void gitClone (char *url);`
Clone a repository to the current directory
@param url: the url of the repository


### git clone repo to the specified directory
`void gitCloneDir (char *url, char *dir);`
clone a repository to a specific directory
@param url: the url of the repository
@param dir: the directory you want to clone the repository to


### git add
`void gitAdd (char *file);`
Add a file to the commit  (add file to staging area)
@param file: the file you want to add


### git commit
void gitCommit (char *message);
Commit the staged files
@param message: the message you want to commit with

### git branch
`void gitBranch (char *branch);`
Create a new branch
@param branch: the name of the branch you want to create

### git branch -d
`void gitBranchDelete();`
Deletes current branch

### git checkout
`void gitCheckout (char *branch);`
Checkout a branch
@param branch: the name of the branch you want to checkout

### git push
`void gitPush (char *remote);`
Push the repo to a remote repository (push to remote repo)
@param remote: the remote repository you want to push to

### git merge
`void gitMerge (char *branch);`
Merge a branch into the current branch
@param branch: the name of the branch you want to merge into the current branch


### git pull
`void gitPull (char *remote);`
Pull the current branch from a remote repository
@param remote: the remote repository you want to pull from

### git push
`void gitPushBranch (char *remote, char *branch);`
Push a specified branch to a remote repository
@param remote: the remote name you want to push to
@param branch: the branch you want to push

### git pull
`void gitPullBranch (char *remote, char *branch);`
Pull a specified branch from a remote repository
@param remote: the remote repository you want to pull from
@param branch: the branch you want to pull

### git status
`void gitStatus ();`
Get git status of the current directory// Not set up

### git revert
`void gitRevert (char *commit);`
Revert to a previous commit 
@param commit: the commit you want to revert to






