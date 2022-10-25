# Research
**Time Spent: 10h**

The 1st week assignments are the following; 
* create a new GitHub repository for the project and add the instructor as a collaborator 
* study Git as a version management system  
* examine the Wikidata   
* document the learnings by using the Wiki Markdown language
## Introduction to Git
Git is a widely used version control system for tracking the changes of the software development projects. It is free for everyone and used to handle projects in any scale. 
Git allows multiple project members to contribute to the project on a non-linear development with countless branches. It is very important and critical feature of Git, because software developers may experience conflicts with each other, especially while they are building a new feature on the project. For this purpose Git uses branches to save your changes until they are complete. While the master branch (the main branch) is stable, you can work on a branch. When you're finished, you can combine it with the main branch. In this way, Git allows users to create multiple branches where they find an environment to work on and review other team members' code. The new features are then merged into the main branch, and the system alerts the user if there are any conflicts between the codes. Additionally, Git allows for the logging of changes and the creation of versions with tags, meaning that developers can use git to roll back to earlier versions and earlier commits.



Three stages exist in the Git workflow;
* Working directory: Make changes on your working directory 
* Index: Stage the files and add snapshots of them to your staging area
* Git repository: Make commit that stores the snapshots permanently to your Git directory. Checkout whether any new version exists or not.

Link for the Youtube video that explains GitHub issues: https://www.youtube.com/watch?v=RGOj5yH7evk&t=823s

## Basic Git Commands
* git init

It creates a new local Git repository in the current repository.
```
git init
```
Alternatively, you can create a new repository on a new directory;
```
git init [project name]
```
* git clone

It is used to copy a repository. If the repository is on the remote server, following is used
```
git clone username@host:/path/to/repository
```
If the repository is local;
```
git clone /path/to/repository
```
* git add

It is used to add the files to the staging area.
```
git add <temp.txt>
```
* git commit

It creates a snapshot of the changes and save it to the git directory.

```
git commit –m “Message to go with the commit here”
```
* git config

It is used to set user-specific configuration values like email, username, file format, and so on
```
git config --global user.email youremail@example.com

```
* git status

It displays the list of changed files together with the files that are yet to be staged or committed.
```
git status
```
* git push

It is used to send local commits to the master branch of the remote repository.
```
git push origin <master>
```
* git checkout

It helps you to navigate between branches.
```
git checkout <branch-name>
```
* git branch

It lists, creates the branch. Also, it deletes the branch with -d command.
```
git branch
```
* git pull

It merges all the changes present in the remote repository to the local working directory.
```
git pull
```
* git merge

It is used to merge a branch into the active one.
```
git merge <branch-name>
```
* git stash

It will temporarily save the changes that are not ready to be committed. That way, you can go back to that project later on.
```
git stash
```

## What is Wikidata?

Wikidata is a secondary database project that gathers organized information for Wikipedia, Wikimedia Commons, other wikis in the Wikimedia movement, and beyond. It is open-source, collaborative, multilingual, and free.

**Free:** The information on Wikidata is made available under the Creative Commons Public Domain Attribution 1.0 license, which permits its usage in a variety of contexts. Data may be copied, modified, and distributed without restriction, including for profit.

**Collaboration:** Editors, who choose how to create and maintain material on Wikidata, enter and track data there. Additionally, Wikidata is updated by bots.

**Multilingual:** Modify, use, explore, and reassess all support several languages. Editing in any language is both feasible and encouraged. The entered data is instantaneously available in other languages.

**Secondary Database:** Wikidata keeps track of statements as well as their references to other databases and information about their sources. This supports the idea of verifiability and represents the range of information that is already accessible.

**Collecting Structured Data:** High-level structure makes it possible for computers to interpret and "understand" the data, allowing for simple reuse by Wikimedia projects and other parties.

**Support for Wikimedia wikis:** Wikidata contributes information boxes and connections to other languages to Wikipedia, making editing easier while also enhancing quality. All other languages can access updates in one language.

**Anyone in the world:** Using Wikidata's application programming interface, anybody may utilize it in a wide variety of ways.