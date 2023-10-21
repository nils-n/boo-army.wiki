
#  Handling of merge conflicts 

- in some rare cases GitHub cannot merge your branch with the main branch
- this happens usually when 2 people work on the exact same part of the website -  GitHub doesn't want to make a call who is right and who is wrong
- You have 2 Options from here: 
- If it seems complicated: 
   - go to slack and open a discussion explaining the conflict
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
