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

- usually you get a link after you pushed your code
- you can just also visit the GitHub repository and do the Pull Request manually . It should say something like '[my-branch](https://github.com/nils-n/boo-army/tree/my-branch) had recent pushes 4 minutes ago' 
-  Click on `Compare and Pull Request` and create Request
- post a message in our slack channel asking for someone to approve/review the PR 


##  Approving and Reviewing Pull Requests (PR)

- on GitHub 
- each one of us can approve and review pull requests
- click on `add Review` and if everything is green, click on `Merge Pull Request` or `Squash And Merge`
- this should work in 95 % of all cases
- once the PR is approved and merging is done, I usually delete the branch and start with a fresh branch for the next feature.
```
git checkout main
git branch -D  my-branch
```
- Then, for the next feature, you can start fresh by pulling all the latest changes the shared GitHub `main` branch to your local `main` branch,  and start a fresh branch from there:
```
git checkout main
git pull origin main
git branch my-next-branch
```

##  handling of merge conflicts 

- in some rare cases GitHub cannot merge your branch with the main branch
- this happens usually when 2 people work on the exact same part of the website -  GitHub doesn't want to make a call who is right and who is wrong
- You have 2 Options from here: 
- If it seems complicated: 
   - go to slack and open a discussion po
- If it seems easy to merge: 
   - You could also try to solve the merge conflict on your own:

### Solving a Merge Conflict 

- the solution to is do the merging of the branches manually into the main branch
- you have finished your feature and want to bring your code to the shared `main` branch
- you are currently still on your `(my-branch)`
- switch to your (local) main branch via 
```
git checkout main
```
- get the latest changes from the GitHub `main` branch
```
git pull origin main
``` 
- now add the latest changes from the GitHub `main` branch on to of your branch
```
git merge my-branch -m 'this is a merge message'
```
