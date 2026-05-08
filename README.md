# Github-Simulated-Real--Word-Team-Workflow-


git init : To initialize the current repository 
git add . : Adds the files that have been changed to the stageging area
git restore --staged <file-name> : Helps to move the file from staging area back to the working directory 
git commit -m "message": Helps to move the files from the staging are to the repository 
git reset <hash number>: Helps to move the HEAD to that Hash and unstage all the files that has been commited before
git reset HEAD~1 : Helps to move the HEAD 1 commit back and keeps all the files unstaged
git reset HEAD~n : Helps to move the HEAD n commit back and keeps all the files unstaged
git reset --soft HEAD~1 : Helps to move the HEAD 1 commit back and keeps all the files "Staged"
git reset --hard HEAD~1 : Helps to move the HEAD 1 commit back and restore the files to that old commit state
git reflog : If we use this after the reset --hard it will go back and cancel the changes doen by the git reset --hard HEAD~1
git push : Helps to push the local Repository codes to the remote repository 
git diff : This is used to check the diff between the files in staging phase (same file ) and the one in not staged just modified(same file)
git diff --staged: Helps to find the diff b/w the files in the staging phoase (same files)
git diff commit1 commit2: Helps to find the diff b/w the files b/w two commits
git diff main feature: Helps to find the diff between two branches


git branch: This is used to verify the current branch and its also shows other available branches
git switch -c <branch name > :  This creates and switches to the new branch

