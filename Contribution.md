# Contribute to ekostat calculator

This page describes how you can contribute to the ekostat calculator. 

## Setup repository

1. Fork the repository to your own github account

2. Clone the fork from your github account

3. Add a new remote to point out upstream so you can rebase your work to follow the changes upstream:

        git remote add upstream https://github.com/ekostat/ekostat_calculator.git

4. Fetch the upstream into your clone:

        git fetch upstream


## Workflow 

To contribute to project follow these steps:

1. Update your master:

        git fetch upstream
        git rebase upstream/master

2. Create a working branch for your specific contribution from the updated master

        git checkout -b my_new_contrib_branch

3. Do your changes and commit to branch

4. When you are done with your change you should:

   a. rebase your branch to get your changes on top of upstream master to solve potential conflicts
      that have occurred due to diversion

        git fetch upstream
        git rebase upstream/master

   b. push your branch to your github fork

        git push

5. Login to your github account and go into your fork, you will be prompted with a suggestion to create a pull request of your newly pushed branch.


