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
