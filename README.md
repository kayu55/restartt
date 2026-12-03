# restartt
````
mkdir -p /etc/systemd/system/haproxy.service.d
cat > /etc/systemd/system/haproxy.service.d/override.conf << 'EOF'
[Unit]
After=network-online.target nginx.service xray.service
Wants=network-online.target nginx.service
[Service]
ExecStartPre=/bin/sleep 5
Restart=always
RestartSec=5
EOF
systemctl daemon-reload
systemctl restart haproxy
````

````
(crontab -l 2>/dev/null; echo "@reboot sleep 30 && systemctl restart haproxy") | crontab -
````
## restart slowdns
````

cat > /root/restart-slowdns.sh << 'EOF'
#!/bin/bash
LOAD=$(cat /proc/loadavg | awk '{print $1}')
CHECK=$(echo "$LOAD" | awk '{if ($1 > 3.0) print "PANAS"; else print "ADEM"}')
if [ "$CHECK" = "PANAS" ]; then
  echo "$(date) - Load $LOAD, restart SlowDNS" >> /var/log/slowdns-restart.log
  pkill -f slowdns
  sleep 2
  systemctl restart slowdns
fi
EOF
chmod +x /root/restart-slowdns.sh
(crontab -l 2>/dev/null; echo "*/30 * * * * /root/restart-slowdns.sh") | crontab -
crontab -l
````
## fix saat upgrade haproxy web html ilang
````
# ===== 1. CEK NGINX PORT E (kudune 81) =====
nginx -T 2>/dev/null | grep -E "listen|server_name"

# ===== 2. PATCH HAPROXY BEN WEB KENEK NEH =====
cp /etc/haproxy/haproxy.cfg /root/haproxy.cfg.BACKUP-$(date +%d%m%y-%H%M)

python3 << 'PY'
p="/etc/haproxy/haproxy.cfg"
t=open(p).read()
if "backend web-nginx" not in t:
    t += """
backend web-nginx
    mode http
    balance leastconn
    option http-keep-alive
    server nginx1 127.0.0.1:81 check maxconn 3000
"""
WEB = """    acl is-web hdr(host) -i aryablitar-sgdo.com
    acl is-web hdr(host) -i www.aryablitar-sgdo.com
    acl is-web hdr(host) -i atc.aryablitar.com
    acl is-web hdr(host) -i cdn.atc.aryablitar.com
    acl is-web hdr(host) -i ws.atc.aryablitar.com
"""
# Patch frontend multiports (HTTP 80)
if "use_backend web-nginx if is-web" not in t:
    t = t.replace("    acl is-connect method CONNECT\n    use_backend vless-ws if is-vless",
                  "    acl is-connect method CONNECT\n"+WEB+"    use_backend vless-ws if is-vless")
    # Tambah use_backend web-nginx sawise ssh-ws, neng 2 frontend (multiports + bug-sni)
    t = t.replace("    use_backend ssh-ws if is-connect\n    default_backend ssh-ws",
                  "    use_backend ssh-ws if is-connect\n    use_backend web-nginx if is-web\n    default_backend ssh-ws")
    open(p,"w").write(t)
    print("OK - patch web-nginx berhasil")
else:
    print("Wes ke-patch, gak usah dobel")
PY

# ===== 3. RESTART + TES =====
haproxy -c -f /etc/haproxy/haproxy.cfg && systemctl restart haproxy
sleep 2
curl -s -o /dev/null -w "WEB HTTP : %{http_code}\n" http://aryablitar-sgdo.com/
curl -sk -o /dev/null -w "WEB HTTPS: %{http_code}\n" https://aryablitar-sgdo.com/
curl -s -o /dev/null -w "VMESS    : %{http_code} (400 = normal, tekan XRAY)\n" http://aryablitar-sgdo.com/vmess
````
