The way how to make the develop branch(hoge) latest:  
We use ‘rebase’ command.  
In the example below, I try to get the latest changes of master branch into hoge branch.  

1. Make the local develop branch latest
```
$ git checkout develop
$ git pull origin develop
```

2. Rebase
```
$ git checkout feature_*
$ git rebase develop
```
->if no conflicts happen, go to 4.

3. Solove conflicts  
If conflicts happen, modify the files and add them to index.
```
$ vi conflictFile1.txt
$ git add conflictFile1.txt
$ git rebase —continue
```
If another conflicts happen again, do the same above.  
Repeat the above process until all conflicts solved.  

If you want to quit the rebase, type the command below  
```
$ git rebase --abort
```

4. git checkout develop
5. git merge --no-ff feature_*
6. git push origin develop

4-1. Push  
Push the develop branch 

5. Create a new pull request
