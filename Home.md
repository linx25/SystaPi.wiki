# SystaPi install without dnsmasq: 




`
[Unit]
Description=Systa REST API Server
Wants=network-online.target
After=network-online.target

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/SystaRESTServer
ExecStart=/usr/bin/java -Dfile.encoding=UTF-8 -classpath /home/pi/SystaRESTServer/bin:/home/pi/SystaRESTServer/lib/* de.freaklamarsch.systarest.SystaRESTServer
Restart=on-failure
RestartSec=30s

[Install]
WantedBy=multi-user.target`