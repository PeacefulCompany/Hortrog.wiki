# What is git flow
Git flow is how we agree to organize our git repo

# Branches
As recommended by the module we are using gitflow. This is mainly the process whereby there is a master branch and off that branch is the dev branch. Dev branch is used for development.

## Features
When you need to create a new feature first branch of of dev into a feature branch. Name this branch feat/xxx where xxx is a descriptive name of your feature. For example feat/sprite-loader. Work on this branch committing as needed and then on completion create a pull request from feat/xxx into dev. This will then need to be reviewed by at least one other person before a merge is completed.

## Release
We will also be adapting the idea of a release branch from gitflow. Here you will create a branch off of dev with a breanch labeled release/x where x is the number of the release. Then you will commit the final finishing touches required for a demo. When this is finished create a pull request into main. This will then need to be reviewed by at least two other people before a merge is completed.

When creating a release branch, use the naming convention `release/xxx`, where `xxx` is a short feel-good message to any member of the team. For example
```
release/matilda-is-the-best
```

## Hotfix
In the unfortunate event that a quick fix needs to be made on demo day when you cannot follow proper due process then a hotfix branch called hotfix will be made off of main and after this is finished create a pull request into main which will again need two people to review before a merge can be completed.
# Deleting
Once a feature, hotfix or release branch is merged that branch can and must be safely deleted.
# Commits
Commits should be made at the developers discretion but try to only commit when significant change is made, i.e. don't commit every comment. Please use descriptive names for your commit messages and should always start with a verb. Also as above stated you cannot commit directly to dev or main. Unless you are this narcissist who thinks he is above the rules.
![image](https://github.com/Questionable-Engineering-Decisions/Hortrog/assets/91372554/e8e340d8-a514-4d0a-afa8-2038b264a0a6)
