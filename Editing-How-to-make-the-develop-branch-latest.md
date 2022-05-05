The way how to make the develop branch(hoge) latest:  
We use ‘rebase’ command.  
In the example below, I try to get the latest changes of master branch into hoge branch.  

1. Make the local master branch latest
```
$ git checkout master
$ git pull origin master
```

2. Rebase
```
$ git checkout hoge
$ git rebase master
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
4. Push  
Push the hoge branch 

5. Create a new pull request

### Reference
http://sota1235.com/blog/2015/03/19/git-rebase.html (Japanese)