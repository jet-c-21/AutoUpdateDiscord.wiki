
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

# 4. enable service
```bash
sudo systemctl start update-discord.service && \
sudo systemctl status update-discord.service
```