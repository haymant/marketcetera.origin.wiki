# Sync from MarketCetera

Init svn from marketcetera.
```
svnadmin create m1
svnsync init file:///home/lee/git/m1 https://source.marketcetera.org #may need to copy pre-revprop-change.tmpl to pre-revprop-change, and modify it to return 0
svnsync sync file:///home/lee/git/m1
#above steps are for 1st time only
```

We could convert SVN repository to git repository via:
```
cd /home/lee/git/m3 #goto an empty directory
svn2git file:///home/lee/git/m1/root #convert the SVN repo to git repo in the dir
```

Let's keep the local git repo to github:
```
git remote add origin https://github.com/haymant/marketcetera.origin.git
#so that you could use it without SVN installed
git clone https://github.com/haymant/marketcetera.origin.git /home/lee/git/m3
```

Execute the following commands when MarketCetera updates codes:

```
svnsync sync file:///home/lee/git/m1
```

After updateing the local SVN repo, you could convert it to git repo again and then push to github.
```
git push --all origin
git push --tags origin
```