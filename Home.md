Welcome to the boo-army wiki!

This thread is to keep all `git` commands in one place. 


## create local copy 

- if you work on gitpod, you should be able to open this repo as as it is based on [CI gitpod template ](https://github.com/Code-Institute-Org/gitpod-full-template)
- if you work locally, open your terminal and navigate to a folder for your repo, then type:

```bash
git clone https://github.com/nils-n/boo-army.git
```

## Create a branch 

- navigate into the folder
```bash
cd boo-army
```
- you are now on the `main` branch by default 
- the first step is always to bring your `main` branch in sync with the main branch from the `GitHub` main branch by
```bash
git pull origin main
```
- if it says `Already up to date.` you can now create a branch with
```
git branch alex-branch
```

## Working on a branch

- switch to your branch : 
```
git checkout alex-branch
```
- now you should have switched from `(main)` to `(my-branch)` 
- get the latest changes from our shared Github
```
git pull origin main
```
- start working on your feature, add your changes via 
```
git add .
git commit - m 'this is a commit message on my-branch'
```
- once finished  you can create a pull request to merge your code with the shared `main` branch

```
git push origin alex-branch
```



##  create a pull request 

- visit our GitHub repository . It should say something like 'alex-branch had recent pushes 4 minutes ago' 
-  Click on `Compare and Pull Request` and create Request
- post a message in our slack channel asking for someone to approve/review the PR 


##  Approving and Reviewing Pull Requests (PR)

- on GitHub 
- each one of us can approve and review pull requests
- click on `add Review` and if everything is green, click on `Merge Pull Request` or `Squash And Merge`
- this should work in 95 % of all cases
