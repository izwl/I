```
time seq 1 40 | xargs -P40 -I{} curl -x 192.168.12.12:1080 http://google.com/generate_204 -w '%{time_total}\n'
time seq 1 40 | xargs -P40 -I{} curl -x 192.168.78.90:7890 http://google.com/generate_204 -w '%{time_total}\n'
time seq 1 40 | xargs -P40 -I{} curl -x 192.168.26.4:30001 http://google.com/generate_204 -w '%{time_total}\n'
```
```
dig @doh.co.fo +https=/dns-query/doh_TKBqOYfo0MXE27TDaiNJR5 +short AAAA r5---sn-ni57dn7d.googlevideo.com
```
```
for i in $(seq 0 255); do
  (
    curl ip.sb --resolve ip.sb:80:172.65.90.$i \
      -I -s --connect-timeout 2 -m 3 \
      | tr -d '\r' \
      | grep -i '^cf-ray:' \
      | awk -v ip="172.65.90.$i" '{split($2, colo, "-"); print ip, colo[2]}'
  ) &
done | sort -V
```
```
for i in $(seq 0 255); do
  (
    ip="172.64.52.$i"
    t=$(curl --resolve speed.cloudflare.com:80:$ip -s speed.cloudflare.com/cdn-cgi/trace -o /dev/null -w '%{time_total}')
    if [ $? -eq 0 ] && [ -n "$t" ]; then
      echo "$ip $t"
    else
      echo "$ip timeout"
    fi
  ) &
done | sort -V
```
