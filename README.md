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
