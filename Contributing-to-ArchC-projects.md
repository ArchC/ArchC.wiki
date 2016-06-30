#### To make contributions you should:

1. Fork the repository.
1. Create a new branch to commit your changes (I will explain it below).
1. Make commits in series as short as possible - avoid adding a lot of unrelated patches in the branch.
1. Make a pull request from the selected branch in your fork to the Master branch in the official repository. If you want to create a new branch in the official repository, discuss it with the community before. The pull request subject should be short and descriptive; issues linked to it should be in its request message, not in the commit messages. 
1. Wait for reviews

#### May I fork the repository and commit my changes in the master branch?

Yes, you can but it's not recommended. The GitHub Pull Request (PR) works binding two branches and all modification in the origin branch will change the PR in the official repository. So, **if you chose the master branch in your fork to apply the changes, you shouldn't modify this branch until the PR end**. 

#### How ArchC commiter will apply the Pull Request?

The ArchC commiter doesn't use the GitHub's automatic Merge button to apply the PR. Instead, he/she will rebase the PR onto the current master branch, then push the changes directly to the master branch (via command line). The commands for commiter to integrate a PR will then be as following:
```bash
git checkout -b <new-branch>
git pull https://github.com/<user>/<project>.git <branch>
git chechout master
git rebase <new-branch>
git branch -d <new-branch>
git push 
```

