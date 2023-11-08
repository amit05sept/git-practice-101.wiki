# Welcome to the git-practice-101 wiki!

This documentation contains all the _errors_ that I faced while learning GIT and GITHUB and the _solutions_ that I found after so many struggles. This documentation exists because I had a very difficult time understanding 'GIT' after numerous studies and clarification I have started to get a hold on the concept. Although the solution to the errors is available on the internet, finding the right and good solution is what makes it very difficult. Therefore this documentation will contain all the basic as well as hard-to-find errors and their solutions.

So let's begin this journey. This is going to be **fun**.

## Points to remember
* Have fun while learning.

## How to connect our folder to GitHub?
This question has multiple cases 
* you have a GitHub repository and you want to connect your folder.
* you do not have a GitHub repository but you want to start adding things to your folder.
* In case you want a GitHub repository and then you want to add files into it, then create a github repository first and then this case becomes the first case itself.


Let's look into both one by one.


1. This has multiple cases 
    * when you just have created a completely new github repository. 
    * When there are things present already and now you want to continue in that same repository.
    * When the repository is newly created and is empty.

let's look at the first one 

#### ERROR: `failed to push some refs to 'URL_OF_THE_REPOSITORY'`


**Solution 1.**


**Step 1.** `git remote add origin URL_OF_THE_repository`


  this will connect your folder to your online github repository

**Step 2.** `git pull --rebase origin main`


  this will pull all the things from the online github to your local and bring their head to the same point.

**Step 3.** `git push -u origin`


  now if you add any new change and want to make it visible online then, this command will help.


#### ERROR: fatal: The current branch main has no upstream branch.
** Description ** : when I was trying to push into origin this showed up

** solution ** : To push the current branch and set the remote as upstream, use : `git push --set-upstream origin main`






