#### TO Show commit changes 
```
git show COMMIT 
```

#### revert git repo to a commit
```  
git reset --hard COMMIT
```

####To rollback 10 commits back:
```
git reset --hard HEAD~10
```

####To show repo version:
```
git describe --tags
```

####To forth and back repo version:
```
git reflog
git checkout <hash of a commit>
```


####git to a tag:
```
git clone repo-name 
git tag -l  // list tags
git checkout tags/<tag_name>    //checkout a specific tag
git checkout tags/<tag_name> -b <branch_name>   //checkout and create a branch
```

find tag contain patch
```
git tag --contains commit-hash
```