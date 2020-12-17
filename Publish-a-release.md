```
# On dev branch : 
- make fullrelease 

# 0.2.6dev -> 0.2.7 => yes
# commit => yes 
# push => no
# Upload to Pypi => yes
# 0.2.6 -> 0.27dev ==> yes
# commit => no 

- git stash 
- git checkout master 
- git merge devel 
- git push 
- git checkout devel
- git stash pop

```