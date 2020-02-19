Example systemd service with pipenv:
```
[Unit]
Description=Telegram Group Easyauth
After=network.target

[Service]
User=simonsmh
Restart=always
Type=simple
WorkingDirectory=/opt/telegram-group-easyauth
ExecStart=/usr/bin/pipenv run python main.py %i.yml

[Install]
WantedBy=multi-user.target
```
Enable this systemd service:
```
systemctl enable --now telegram-group-easyauth@config
```