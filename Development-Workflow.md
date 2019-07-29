## Introduction
We base our workflow on two blogs posted [here](http://blog.hasmanythrough.com/2008/12/18/agile-git-and-the-story-branch-pattern) 
and [here](http://reinh.com/blog/2009/03/02/a-git-workflow-for-agile-teams.html). These posts detail
the advantages of this workflow. I will not reiterate them here. You can get the scripts described 
in this document from [here](https://github.com/spaulaus/gitscripts). We only use `gup` to keep our 
work updated.

The following sections outline a workflow that allows developers to develop parallel features. We 
strive to keep version control history as linear as possible. We promote cohesive change sets 
represented by individual branches. This branching and merging strategy will 
1. ease continuous integration of new features, 
2. allow devs to treat bugs and hotfixes like features,
3. reduce bottlenecks getting working code to production,
4. allow feature re-prioritization,
5. ease code reviews, 
6. simplify quality assurance, 
7. and enable continuous integration/deployment.

This workflow will feel familiar to individual developers. There is a learning curve, but it should
be small. It's critical that all developers follow the workflow. Below we list critical points in 
the process. 

1. You must execute all the commands for a given step. 
2. Never use `git pull` to sync your local repo with the remote. This workflow depends on the use 
of `git fetch` and `git rebase –p` to update local repositories. This is critical.
3. You will sometimes run into merge conflicts when rebasing. Resolving conflicts is not covered in
this workflow. If you are not comfortable resolving conflicts, contact the release manager.
4. Always `git fetch` and `git rebase –p` master onto itself before merging your feature branch. 
(see point #1)
4. Always `git fetch` and `git rebase –p` master onto itself before merging your feature branch. 
(see point #1) 
5. Always use the `--no-ff` flag when merging features into the master.  `git merge --no-ff feature/myNewFeature`
6. Rebase your feature branches onto master daily. This prevents stale branches and eases merge 
conflict resolution.

## Branches
### Branch Summaries
| Name                                    | Allowed Branches | Merge Into | Direct Commits? |
|-----------------------------------------|------------------|------------|-----------------|
| master                                  | feature/bug      | N/A        | No              |
| feature/\<github_id\>-\<short-summary\> | None             | master     | Yes             |
| bug/\<github_id\>-\<short-summary\>     | None             | master     | Yes             |

### master
Tested, Production ready code. Successful builds from the HEAD of this branch deploy to production. 
**Never delete or directly commit this branch!** 

### feature/
Feature branches provide the main development pathway. They exist in the developer's local 
environment. They get pushed up to the remote when
1. the feature is ready for QA, 
2. developers need to collaborate, 
2. or the feature is ready to merge. 

These branches need rebased onto master daily. **This is mandatory.** Name the branches after the 
Github issue that they implement or relate to. For example, 
[Issue 76](https://github.com/dolosse/dolosse/issues/76) would have a name of 
`feature/76-create-logo`. 

### bug
Fixes issues that made it into master. We shouldn't have too many of these. They follow the same 
workflow and merge rules as dev.

## Development Workflow
### 1. Get the latest updates
Ensure master is up to date. 
```
git fetch --all --prune
git checkout master
git rebase –p origin/master
```
or
```
git gup master
```
### 2. Create your feature branch
Create a new branch based on master with a name following the convention above. 
```
git checkout -b feature/<github_id>-<short-summary>
```
### 3. Craft your code
Commit code to your feature branch as needed during development.
```
git checkout feature/<github_id>-<short-summary>
<Make some awesome changes>
git commit –am “your commit message”
git fetch --all --prune
git checkout master
git rebase -p origin/master
git checkout feature/<github_id>-<short-summary>
git rebase -p master
```
or 
```
git checkout feature/<github_id>-<short-summary>
<Make some awesome changes>
git commit –am “your commit message”
git gup feature/<github_id>-<short-summary> master
```
### 4. Push to remote
When ready for review, push the code to the remote repository. 
```
git push -u origin feature/<github_id>-<short-summary>
```
### 5. Ensure that all CI tests pass
Ensure that all CI tests pass. If any of the tests fail, then return to step 3.  
![](https://travis-ci.org/dolosse/dolosse.svg?branch=master)
### 6. Create a PR
Once the CI checks pass, create a pull request. Make sure that you are requesting
to merge your changes into `dolosse/dolosse/master`.
### 7. Assign PR to QA team
The QA team will review the functionality, and check all requirements. If they request any changes, 
then the dev can make them directly on the feature branch and push them to the remote. 
### 8. Assign PR to Code Reviewer
Once QA has completed their work and approved the code, it needs reviewed. A senior developer 
should review the code to ensure that it meets quality standards. They should also check that the 
code passes all linting tests.
### 9. Assign PR to Release Manager
Once the team completes all quality checks, assign the PR to the Release Manager. The RM will verify 
that everything is in order and complete the PR. The RM will create a tag associated with the new 
work. 

## Tips
1. Configure Git to use the `rerere` command when resolving conflicts. Run 
`git config --global rerere.enabled true` to set this, or in your global `.gitconfig` like so:  
    ```
    [rerere]
    enabled = true
    ```
2. Install TortoiseGit/GitKraken/gitk/whatever. They really help ease 
committing, diffing files, and visualization.
3. When renaming files use `git mv` instead of renaming the file. Not doing this will create a break
in the file history and increase repo size.
4. If add files to your repository that you subsequently want to remove without 
deleting them from your filesystem use the following command, use `git rm` with the `--cached` flag,
for instance:
    ```
    git rm --cached myfile.foo
    ```
    This will remove the file from the repository, but not from your filesystem. Keep in mind that 
    this is not a total solution since when other developers pull down your commit *their version 
    of myfile.foo will be deleted!*