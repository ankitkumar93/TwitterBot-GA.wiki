# Using GitHub
Below are some guidelines on how to use GitHub for this project. We must try to adhere to them as much as possible, but changes are always welcome. Changes should be handled as described in the guidelines below.

## Branching
 + The main production branch is master which is not to be touched till we have enough work in develop to push out a final release or a beta.
 + The development branch is develop. We would be pushing in all our updates into this branch. We would primarily work with issue based branching in order to keep track of all our issues and the corresponding work related to that issue. This means for any code/ documentation we add, we need to first create an issue if does not already exist. For naming branching its better to name name as per the issue ex: issue_01, etc. We can decide upon better names which might convey what the branch is about.
 + Once a developer is done with the work, they should create a pull request and assign it to someone who knows what they have done and can review it. The pull request should be to merge the branch into develop.
 + Once we have a release (final or beta), we can create a pull request from develop into master.

## Milestones
 + We would have weekly milestones called "Sprint #<num>".
 + We can also have a milestone for pending work, i.e. all the bugs we come across and might want to fix soon.
 + We can also have a milestone for work that is not of high priority right now, but might be in future.

## Issues
 + Always assign proper labels to each issue.
 + Issues in the current sprint must be assigned to someone.
 + Issues which are not in the current sprint need not be assigned to anyone.
 + Issues should have proper comments explaining what its about and what is being done.
 + An Issue should be closed, only when another developer (other than the assignee) reviews it.

## Pull Requests
 + A PR must acknowledge the Issue its related to by using proper keywords and referencing the Issue.
 + A PR must be reviewed thoroughly before its merged.
 + An invalid PR must be closed and marked invalid immediately.
 + A PR must be assigned a label depending on its urgency (Urgent, Moderate, Low Prio, etc.).
 + A PR must be assigned to a sprint (best practice being the current sprint or the sprint of the corresponding issue whichever comes first).
 + The branch which a PR merges should be deleted by none other than the developer who worked on that branch, as soon as possible after the merge.
 + The author of a PR must clearly mention what all changes are being incorporated in that PR. All the work must be properly explained in order to improve the understanding of the assignee.

## Git Command Line
```
   Pull: git pull
   Pull a branch into current branch: git pull origin <branch>
   Push a branch: git push -u origin <branch>
   Branch off a branch: git branch -b <new_branch> <existing_branch>
   Add Current Dir to Commit: git add .
   Add a File to Commit: git add <filename>
   Generate a Commit: git commit -m <message>
```
   
**Note: Please do not use the commands below unless its absolutely neccessary**
````
   Revert back to a Previous Commit (Don't delete the changelog): git revert <commit_hash>
   Revert back to a Previous Commit (HARD Reset - Delete the changelog): git reset --hard <commit_hash>
```
<br>
**Note:** Previous Commit can be referenced by HEAD.