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