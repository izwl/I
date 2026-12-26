```
for i in `seq 1 3`; do dig @doh.co.fo +https=/dns-query/doh_TKBqOYfo0MXE27TDaiNJR5 +short AAAA google.com; done
```
