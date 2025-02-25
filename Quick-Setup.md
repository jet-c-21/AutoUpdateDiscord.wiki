
# 1. clone the repo
```bash
gh repo clone jet-c-21/AutoUpdateDiscord && \
cd AutoUpdateDiscord
```

# 2. move main shell script into `/opt`
```bash
sudo cp update_discord.sh /opt/update_discord.sh && \
sudo chmod +x /opt/update_discord.sh
```

# 3. move service file to systemd
```bash
sudo cp update-discord.service /etc/systemd/system/
```

# 4. handle service file execution
```bash
sudo sed -i 's|/opt/AutoUpdateDiscord/update_discord.sh|/opt/update_discord.sh|' /etc/systemd/system/update-discord.service && \
sudo systemctl daemon-reload
```

# 5. enable service
```bash
sudo systemctl start update-discord.service && \
sudo systemctl enable update-discord.service && \
sudo systemctl status update-discord.service
```