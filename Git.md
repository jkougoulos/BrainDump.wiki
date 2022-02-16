Describe Git here.

Set proxy:
```
git config --global http.proxy http://1.5.9.16:8080
```

Clone project:

```
git clone git://github.com/xxxyyy master
```

```
git clone https//github.com/username/koko.git
```

save all changes locally
```
git commit -a
```

send changes
```
git push origin master
```

add file for commit 
```
git add xxx.xx
```

commit with message
```
git commit -m "koko"
```

get fresh from repo
```
git pull origin master
```


If you instead want to drop all your local changes and commits, fetch the latest history from the server and point your local master branch at it like this
```
git fetch origin
git reset --hard origin/master
```
