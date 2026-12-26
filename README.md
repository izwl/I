```
dig @doh.pub +https 3.11603.dynv6.net AAAA +short
```
```
for i in `seq 1 20`; do dig @119.29.29.29 3.11603.dynv6.net +short AAAA; done
```
