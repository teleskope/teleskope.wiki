# Rebasing
#git

You’re working on a fat branch. In the meantime some other commits have happened to master. You need to get your branch up to date before introducing your new commits. 

1. checkout to your local master branch and `git pull` to make sure your master is up to date with origin master
2. checkout to your feature branch and rebase with master `git rebase master`
3. You may need to fix any rebase conflicts, in which case your branch will now be waiting fro you. Fix the files with errors and then stage them  one at a time using `git add <file path>` or fix them all first then stage them all using `git add .`. DONT COMMIT. 
4. instead of committing you will be continuing the rebase by running `git rebase --continue` which will either finish the rebase or will move onto another set of merge conflicts you will need to resolve by repeating step 3 & 4. 
	1. If you want to abort your rebase at anytime, use `git rebase --abort`
5. Once you’re finished rebasing you can make sure that your new branch commits are on top of the latest master commits by running `git log`