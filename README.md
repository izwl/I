```
for i in `seq 1 3`; do dig @doh.co.fo +https=/dns-query/doh_TKBqOYfo0MXE27TDaiNJR5 +short AAAA www.youtube.com; done
```
```
dig @doh.co.fo +https=/dns-query/doh_TKBqOYfo0MXE27TDaiNJR5 +short AAAA youtube.com
```
```
for i in `seq 1 20`; do dig @119.29.29.29 3.11603.dynv6.net +short AAAA; done
```
