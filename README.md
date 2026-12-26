```
for i in `seq 1 3`; do dig @doh.co.fo +https=/dns-query/doh_TKBqOYfo0MXE27TDaiNJR5 +short AAAA r5---sn-ni57dn7d.googlevideo.com; done
```
```
for i in $(seq 0 255); do
  (
    curl http://www.cloudflare.com \
      --resolve www.cloudflare.com:80:172.65.90.$i \
      -I -s --connect-timeout 2 -m 3 \
      | tr -d '\r' \
      | grep -i '^cf-ray:' \
      | awk -v ip="172.65.90.$i" '{split($2, colo, "-"); print ip, colo[2]}'
  ) &
done | sort -V
```
