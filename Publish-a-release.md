```bash

git checkout devel 
prerelease # 0.3.4dev -> 0.3.5 
release # Create Tags 
git checkout master 
git merge devel 
git checkout devel
postrelease 

```