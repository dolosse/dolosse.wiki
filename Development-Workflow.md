**[Joel Marshall](https://github.com/joelmdev), CEO, [Tusk Software](https://tusksoft.com) graciously provided this document under the MIT License.**

You can obtain the git scripts described in this document from his [official repository](https://github.com/joelmdev/gitscripts). 

# Important Information
I have done some formatting and editing, but the core tenants of the workflow are identical to the original. Joel designed this workflow for single repository use. I've broken this guide into two parts: [Collaborators](#collaborator-workflow) and [Forks](#fork-workflow). <!-- That sounds like some kind of hillbilly game...--> The biggest difference between the two is that Forks will be unable to take advantage of the gitscripts described above. 

# Overview
The objective of this document is to outline a workflow which will allow multiple developers to develop disparate features simultaneously while keeping version control history as linear as possible and promoting cohesive change sets represented by individual branches. If followed correctly the branching and merging strategies outlined here will ease continuous integration of new feature development into the code base and allow for bugs to be tackled and pushed to production with a minimum of friction. Features can be developed and deployed independent of their development timeline.

# Important Points About this Workflow
This workflow differs significantly from the way many developers are used to using Git. While there is a learning curve for the individual developer, adhering to the process benefits for the team in terms of ease of code review, compatibility with Continuous Deployment techniques, and readability of development history. It is very important to follow this process precisely, and there are several steps that are easy to overlook when first learning the steps of the workflow. The following points are covered in detail in various sections of this document, but are listed here for emphasis due to their importance to this workflow process.

- In order for this workflow to be successful, you must execute all the commands for a given step. 
- Never use `git pull` to sync your local repo with the remote. This workflow depends on the use of `git fetch` and `git rebase –p` to update local repositories. This is critical.
- You will occasionally run into merge conflicts when rebasing. Resolving conflicts is not covered in this workflow. If you are not comfortable or not experienced with resolving conflicts, contact the release manager to help walk you through them if they arise.
- Always `git fetch` and `git rebase –p` the development branch onto itself immediately before merging your feature branch. (see point #1)
- Always `git fetch` and `git rebase –p` your feature branch onto the development branch immediately before merging your feature branch. (see point #1)
- Always use the `--no-ff` flag when merging your feature branch into the development branch. For instance, `git merge --no-ff feature-myNewFeature`
- It is highly recommended that you rebase your feature branches onto the development branch daily. This prevents branches from getting stale and eases the resolution of merge conflicts.

This document shows two sets of commands for some steps. Those in grey are the standard git commands that you will need to execute for the step. If you have the aliases that are described in the [Tips] section installed, you can instead run the commands in green, as they provide a more convenient syntax to accomplish the same result as the standard result. You only need to run the commands in grey or in green, not both. See the [Tips] section of this document for additional ways to make using this workflow easier.

# Branches	
## Main Branches
Main branches are permanent branches. They are never deleted and are the branches upon which the production, test, and development servers depend for deployment.
### Master branch
Tested, Production ready code. Successful builds from the HEAD of this branch are deployed to production.

|||
|:--|:--|
| Branches from | N/A | 
| Allowed branches | test, hotfixes |
| Must merge into | N/A |
| Naming convention | master |
| Allow direct commits? | No |

### Test branch
Code that is a clone of production with configuration changes which are handled by the CI server. Used for QA and client review. Successful builds from the HEAD of this branch are deployed to the test server.

|||
|:--|:--|
| Branches from | master | 
| Allowed branches | dev |
| Must merge into | master |
| Naming convention | test |
| Allow direct commits? | No |

### Development branch
Branch for integration testing of new features by the developers. Successful builds from the HEAD of this branch are deployed to the development server.

|||
|:--|:--|
| Branches from | test | 
| Allowed branches | features |
| Must merge into | test |
| Naming convention | dev |
| Allow direct commits? | No |

## Support Branches
Support branches are temporary branches upon which features and fixes are developed. They always merge upwards into the appropriate main branch. Once they are merged upwards and tested, they are deleted.
		
### Feature branches
Branches in local development environments for the purpose of new feature development. Typically not pushed to remote repo except under special circumstances. These contain new functionality whether it be custom development or integration of a module, plugin, etc.

|||
|:--|:--|
| Branches from | dev | 
| Allowed branches | N/A |
| Must merge into | dev |
| Naming convention | IssueID |
| Allow direct commits? | Yes |

### Hotfix branches
Branches for bug fixes in production. Should be a last resort. Give preference to Feature branches where possible.

|||
|:--|:--|
| Branches from | master | 
| Allowed branches | N/A |
| Must merge into | master / possibly test+dev |
| Naming convention | IssueID |
| Allow direct commits? | Yes |

# Collaborator Workflow
## Master branch
The master branch will always contain production ready code. No commits will ever be made directly to master **for any reason.** Advancement of master will be through merges from test and hotfix branches only. Those processes are described shortly. 

## Test branch
The test branch the intermediate branch between development and master. Its purpose is to be as close to a production clone as possible for the purpose of deployment to a test server for QA and client review purposes. Any necessary configuration changes are handled via the CI server. The test branch is only advanced through merges from development and, very rarely, from hotfix branches merged down. Direct commits should never be made to test, nor should branches be based off of this branch.

## Development branch
The development branch is the most active permanent branch. Its purpose is to integrate and test compatibility of newly developed features before merging up into test. The development branch is advanced through merges of feature branches and, very rarely, hotfix branches. Direct commits should never be made to the development branch.

## Feature branches
Feature branches are where all development should take place, and should be named after their corresponding issue number. Feature branches should typically be kept as local branches and should only be pushed to the remote repository when there is need to collaborate on with other developers on the feature. The process for developing and integrating a feature branch is as follows:

### Step 1 - Get the latest updates
Ensure you are on the development branch and that it is up to date with the remote repository. 
```
git fetch --all --prune
git checkout dev
git rebase –p origin/dev
```
or
```
git gup dev
```
### Step 2 - Create your new feature branch
Create a new branch based on the development branch with a descriptive name that follows the naming convention from above.
```
git checkout -b feature-[descriptor]
```
or
```
git cob feature-[descriptor]
```
### Step 3 - Make updates and Commit
Commit code to your feature branch as needed during development.
```
git checkout feature-[descriptor]
<Make some awesome changes>
git commit –a –m “your commit message”
```
#### Step 3a (optional) - Push to remote
If you need to have someone review your work or make their own changes you can push to the remote repository. 
```
git push -u origin feature-[descriptor]
```

### Step 4 - Keep your feature branch up-to-date
The simplest way to keep a feature branch up to date is to keep it local and rebase it on top of the HEAD of the development branch daily. For a local feature branch, you only need to execute the commands in 4a.

If you are collaborating with multiple developers on a feature branch and you have pushed it to the remote repository, the updating/rebasing process is slightly more complex. The feature branch owner should follow the commands on 4b, and collaborators should follow the commands on 4c.  **It is important to follow these commands in order to keep the repository clean and readable.**

#### Step 4a - Update Local Only Feature Branch
If you have not pushed your feature branch to the remote repository, to integrate new work from development into your feature branch, fetch changes from the remote repository and rebase your feature branch on top of development.
```
git fetch --all --prune
git checkout dev
git rebase -p origin/dev
git checkout feature-[descriptor]
git rebase -p dev
```
or
```
git gup feature-[descriptor] dev
```
#### Step 4b - Feature Owner - Remote Branch Update
If you have pushed your feature branch to the remote repository and you are the feature branch owner, to integrate new work from development into the feature branch that has collaborators on the remote, fetch changes from the remote repository, rebase development on top of its respective remote, rebase the feature branch on top its respective remote, and finally rebase the feature branch onto development.  Only the owner of the feature branch should rebase it onto development.
```
git fetch --all --prune
git checkout dev
git rebase -p origin/dev
git checkout feature-[descriptor]
git rebase -p origin/feature-[descriptor]
git rebase -p dev
```
or
```
git gup --update-both feature-[descriptor] dev
```
**IMPORTANT:** If you have pushed your feature branch to the remote repository, you will have to force the push of the rebased feature branch to the remote. ***This is the only circumstance where you will use the “--force” flag when pushing a branch. Never force pushes to the development branch, or any of the other main branches.***
```
git push --force origin feature-[descriptor]
```
#### Step 4c - Feature Collaborator - Remote Branch Update
For the collaborators of a feature branch that has been pushed to the remote repository, to integrate new work on the feature branch, fetch changes from the remote repository and rebase the feature branch on top of the remote.
```
git fetch --all --prune
git checkout feature-[descriptor]
git rebase -p origin/feature-[descriptor]
```
or
```
git gup feature-[descriptor]
```
To push the new changes to the feature branch, use the following command:
```
git push origin feature-[descriptor]
```
### Step 5 - Update dev
Once you are satisfied with the quality of the code for the new feature, you will need to update the development branch with the latest code changes, rebase your feature branch on top of the HEAD of development, merge it into development, and push to the remote repository. 
```
git fetch --all --prune
git checkout dev
git rebase -p origin/dev
git checkout feature-[descriptor]
git rebase -p dev
git checkout dev
git merge --no-ff feature-[descriptor]
git push
```
or
```
git gup feature-[descriptor] dev
git mnf feature-[descriptor] dev
git push
```
### Step 6 - Remove the feature branch
Now we can delete the feature branch locally
```
git branch –d feature-[descriptor] 
```
And if the branch has been pushed, delete it remotely
```
git push origin :feature-[descriptor] 
```

## Hotfix branches
_**NOTE:** The release manager will need to be consulted when creating and merging hotfix branch. These branches should be used sparingly._

Hotfix branches are required when a production bug needs to be squashed before the next production release (ie, before the next time development is merged up into master). Assuming progress on the master branch halts while the hotfix is in progress, the process for creating, developing, merging, and deleting a hotfix branch follows.

### Step 1 - Update Local Master Branch
Switch to master branch and ensure it is up to date
```
git fetch --all --prune
git checkout master
git rebase –p origin/master (if origin/master is ahead of master)
```
or
```
git gup master
```

### Step 2 - Create hotfix branch
```
git checkout -b hotfix-[descriptor]
```
or
```
git cob hotfix-[descriptor]
```

### Step 3 - Commit code as needed
```
git commit –a –m “your commit message” 
```

### Step 4 - Push branch to remote repo only if needed
```
git push -u origin hotfix-[descriptor]
```
### Step 5 - Deploy for testing
Deploy branch to the appropriate server for testing. Use production server only when bug cannot be otherwise reproduced or the bug is critical. On development/production server:
```
git fetch --all --prune
git checkout hotfix-[descriptor]
```
### Step 6 - Keep Feature Branch Updated with Master
For the sake of brevity and DRYness, see step 4 for “feature branches” above, replacing “dev” with “master”. A hotfix branch should not be a long running branch, and as such this step should not be necessary in most scenarios.
 
### Step 7 - Deploy Hotfix to Master
Once you are satisfied with the fix, you will need to ensure it is up to date with the latest version of master, and merge it into master and development.
```
git fetch --all --prune
git checkout master
git rebase -p origin/master
git checkout feature-[descriptor]
git rebase -p master
git checkout master
git merge --no-ff feature-[descriptor]
git checkout dev
git rebase -p origin/dev
git merge --no-ff feature-[descriptor]
git push
```
or
```
git gup feature-[descriptor] master
git mnf feature-[descriptor] master
git gup dev
git mnf feature-[descriptor] dev
git push
```
### Step 8 - Remove the hotfix branch
#### Step 8a - Local
```
git branch –d feature-[descriptor] #this command deletes the branch locally
```
#### Step 8b - Remote (if pushed to remote)
```
git push origin :feature-[descriptor] #and this deletes it from the remote repo
```

# Tips
1. Configure Git to use the `rerere` command when resolving conflicts. This can prevent you from having to manually resolve the same conflict over and over again. Run `git config --global rerere.enabled true` to set this, or in your global .gitconfig like so:
```
[rerere]
enabled = true
```
2. Installing TortoiseGit/GitKraken/gitk/whatever is highly encouraged. It makes the process of committing, visualizing the commit history, and diffing file versions much, much easier.

3. When renaming files in a git repository on Windows, be sure to use git mv instead of renaming the file in Explorer. Msysgit will not pick up on the filename change otherwise and instead will list the original filename as a deleted file and the renamed filename as a new, untracked file. This results in a break in the file’s history when looking at the git log as well as inflation of the repository size as git will create new blobs for what it perceives as a new file. 

4. If you should add files to your repository that you subsequently want to remove without deleting them from your filesystem use the following command, use `git rm` with the `--cached` flag, for instance:
```
git rm --cached myfile.foo
```
This will remove the file from the repository, but not from your filesystem. Keep in mind that this is not a total solution since when other developers pull down your commit *their version of myfile.foo will be deleted!*

# Fork Workflow
Working with forks requires a little bit more work than working in a single repository. I'll outline the steps for keeping your fork in tip top shape. 

## Initialize your forked repository
First we'll need to setup the fork so that you can track the changes from the upstream repository. 

### Step 1 - Fork the repository
Just go to the main repository page and click the fork button at the top. You should probably star and watch while you're there. 

### Step 2 - Add the upstream repository
We'll now add the upstream repository as a remote. This will allow you to keep your feature branches up-to-date with changes in dev. 
```bash
git remote add upstream https://github.com/spaulaus/paass-laughing-conqueror.git
git fetch --all --prune
```
The fetch command will get all the remote branches for you. 

### Step 3 - Checkout upstream/dev
Now you'll need to checkout upstream/dev. Since we have two remotes the checkout command is a little bit different than normal. The `-b` flag tells checkout that it needs to create a new branch called `dev` and set `dev`'s HEAD to match `upstream/dev`
```bash
git checkout -b upstream-dev upstream/dev
```

## Working on Features 
You will repeat Step 5 at least daily. You will repeat Step 6 as often as you want to commit your changes to tracking. 

### Step 4 - Create your feature branch
Before creating the feature branch, make sure you have the latest updates from the upstream dev branch. 
```bash
git fetch --all --prune
git checkout upstream-dev
git rebase –p upstream/dev
git branch feature-[descriptor]
```
If you intend to merge this into upstream/dev then make sure you follow the naming conventions listed [above](#feature-branches). 

### Step 5 - Keep your feature branch updated
It's important to keep your feature branch updated with changes to upstream/dev. If you get too far behind you might run into rebase issues, and nobody likes those. I recommend you repeat this step daily. 
```bash
git fetch --all --prune
git checkout upstream-dev
git rebase -p upstream/dev
git checkout feature-[descriptor]
git rebase -p upstream-dev
```

### Step 6 - Make your changes
Commit changes to your repository as often as you need/want to. 
```bash
git commit -a --author=<author> -m <message>
```
If you've created new files and want them tracked you can add them with 
```bash
git add <path to file>
```
**Note:** Do **not** use the `-A` flag as this can cause git to commit unwanted files to the repository. We had to remove 200 MB text files from the repository due to carelessness using this flag. 

### Step 7 - Push changes to your remote branch
This step assumes that you have not pushed anything to this remote from another local. 
```
git fetch --all --prune
git checkout upstream-dev
git rebase -p upstream/dev
git checkout feature-[descriptor]
git rebase -p upstream-dev
git push origin feature-[descriptor]
```

### Step 8 - Create a PR
Once you're happy with your changes you can create a pull request. Make sure that you are requesting to merge your changes into `spaulaus/paass-laughing-conqueror/dev`.
![Pull Request Example](https://raw.githubusercontent.com/wiki/spaulaus/paass-laughing-conqueror/pics/pull-request-example.png)

[![Analytics](https://beaconimagepaass.appspot.com/UA-116276466-2/wiki/developer-handbook/git-workflow?pixel)](https://github.com/spaulaus/ga-beacon)