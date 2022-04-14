# Sync from MarketCetera

Init svn from marketcetera.
```
svnadmin create m1
svnsync init file:///home/lee/git/m1 https://source.marketcetera.org #may need to copy pre-revprop-change.tmpl to pre-revprop-change, and modify it to return 0
svnsync sync file:///home/lee/git/m1
#above steps are for 1st time only
git clone https://github.com/haymant/marketcetera.origin.git /home/lee/git/m3
```

Execute the following commands when MarketCetera updates codes:

```
svnsync sync file:///home/lee/git/m1
cd /home/lee/git/m3
svn2git file:///home/lee/git/m1/root 
git push --all origin
git push --tags origin
```