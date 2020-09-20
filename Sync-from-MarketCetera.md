# Sync from MarketCetera

Init svn from marketcetera.
```
svnsync init file:///home/lee/git/m1 https://source.marketcetera.org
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