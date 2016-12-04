#### To make contributions you should:

1. Fork the repository.
1. Create a new branch to commit your changes (I will explain it below).
1. Make commits in series as short as possible - avoid adding a lot of unrelated patches in the branch.
1. Make a pull request from the selected branch in your fork to the Master branch in the official repository. If you want to create a new branch in the official repository, discuss it with the community before. The pull request subject should be short and descriptive; issues linked to it should be in its request message, not in the commit messages. 
1. Wait for reviews

#### Coding style

ArchC is adopting the [LLVM coding style](http://llvm.org/docs/CodingStandards.html) in the whole project. So, new contributions must be formatted correctly. We recommend the ClangFormat tool (standalone or editor plugins) to easy your work. If you patch a legacy non-standard code, you must fix this code.

* ClangFormat for vim: https://github.com/rhysd/vim-clang-format
* ClangFormat for atom: https://atom.io/packages/clang-format


#### Writing good commit messages

Good commit messages serve at least to speed up the reviewing process and to help the future maintainers of ArchC (it could be you!), in the future, to find out why a particular change was made to the code or why a specific feature was added. The GitHub [Commit Guidelines](https://git-scm.com/book/ch5-2.html#Commit-Guidelines) should help you. 

##### Reminders:

* Write the summary line and description of what you have done in the imperative mode, that is as if you were commanding someone. Start the line with "Fix", "Add", "Change" instead of "Fixed", "Added", "Changed".
* Always leave the second line blank.

##### ArchC specific tags:

Some tags can help the ArchC contributors to find errors and track down modifications. 
You can add these tags in the summary line.

* ``[NFC]`` / No Functionality Change. This patch does not change anything 
visible to a user, for instance a comment-only change. You should skip 
this patch when bisecting or looking for a patch that broke something.
* ``[NFCI]`` / No Functionality Change Intended. This patch rewrote 
something but ultimately should work exactly the same way for all 
well-defined inputs. Do not skip this when bisecting. Useful to 
understand why there is no test for the change (it's behaviour 
preserving!) and for reviewers to look for cases where the behaviour did 
change.

#### May I fork the repository and commit my changes in the master branch?

Yes, you can but it's not recommended. The GitHub Pull Request (PR) works binding two branches and all modification in the origin branch will change the PR in the official repository. So, **if you chose the master branch in your fork to apply the changes, you shouldn't modify this branch until the PR end**. 

#### How ArchC commiter will apply the Pull Request?

The ArchC commiter doesn't use the GitHub's automatic Merge button to apply the PR. Instead, he/she will rebase the PR onto the current master branch, then push the changes directly to the master branch (via command line). To help the reviews, we use the [Reviewable Tool](https://reviewable.io/). 

