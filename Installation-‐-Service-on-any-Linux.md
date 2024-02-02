# iGotify Notification Assistent - Service

You can run the Assistent as a service under any linux distribution.

> [!NOTE]
> Thanks to @nicedevil007 for writing this installation guide for linux

> [!IMPORTANT]
> Please be aware of the difference between **systemd** and **openrc-run** services (both are described)

## Let's get started

### Dependencies for Alpine
```bash
apk update
apk add libstdc++ icu-libs wget curl bash
```

### Default installation part on any Linux
```bash
# Download and install dotnet on your system
curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin -c 8.0

# Add dotnet to `$PATH`
echo 'export DOTNET_ROOT=$HOME/.dotnet' >> ~/.bashrc
echo 'export PATH=$PATH:$HOME/.dotnet' >> ~/.bashrc
source ~/.bashrc

# Download the latest version of my Assistant binaries
RELEASE=$(curl -s https://api.github.com/repos/androidseb25/iGotify-Notification-Assistent/releases/latest | grep "tag_name" | awk '{print substr($2, 3, length($2)-4) }')
wget https://github.com/androidseb25/iGotify-Notification-Assistent/releases/download/v$RELEASE/iGotify-Notification-Service-amd64-v$RELEASE.zip

# unzip them
unzip iGotify-Notification-Service-amd64-v$RELEASE.zip

# move them to a more suitable directory
mv iGotify-Notification-Service-amd64 /opt/iGotify

# cleanup
rm -rf iGotify-Notification-Service-amd64-v$RELEASE.zip

# get variables with locations
DOTNET=$(which dotnet)
IGOTIFY=/opt/iGotify

# Please enter the Client Token
read TOKEN

# Please enter the Gotify URL with port if not 443 (f.e.: http://localhost:8680 or https://igotify.mydomain.example)
read GOTIFYURL
```

### Serivce Part on *systemd Linux*
```bash
# create systemd service file
cat <<EOF >/etc/systemd/system/iGotify.service
[Unit]
Description=iGotify

[Service]
WorkingDirectory=$IGOTIFY
ExecStart=$DOTNET '$IGOTIFY/iGotify Notification Assist.dll'
Restart=always
RestartSec=10
KillSignal=SIGINT
SyslogIdentifier=log.igotify
#User=root
Environment="ASPNETCORE_ENVIRONMENT=Production"
Environment="IGOTIFY_CLIENT_TOKEN=$TOKEN"      # create a client in gotify an add here the client token
Environment="GOTIFY_SERVER_URL=$GOTIFYURL"  # gotify server url 
Environment="ASPNETCORE_URLS=http://0.0.0.0:8681"
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
EOF

# reload the daemon
systemctl daemon-reload

# enable autostart and start iGotify
systemctl enable --now iGotify.service
```

### Serivce Part on *openrc-run Linux*
```bash
# create openrc-run service file
cat <<EOF >/etc/init.d/iGotify
#!/sbin/openrc-run
export IGOTIFY_CLIENT_TOKEN=$TOKEN
export GOTIFY_SERVER_URL="$GOTIFYURL"
export ASPNETCORE_URLS="http://0.0.0.0:8681"
export ASPNETCORE_ENVIRONMENT=Production

name="iGotify Notification Service"
description=""
supervisor="supervise-daemon"
pidfile="/var/run/iGotify.pid"
command_args_foreground="--foreground"
command="$DOTNET '$IGOTIFY Notification Assist.dll'"
command_args=""
command_user="root:root"
command_args_background="-p ${pidfile}"
EOF

# make the init script executable
chmod +x /etc/init.d/iGotify

# enable autostart
rc-update add iGotify

# start iGotify
service iGotify start
```

## Hints for Debugging

Make sure you are on version 8 of dotnet
```bash
dotnet --version
```

Check the status of the Service
```bash
# systemd version
systemctl status iGotify
```

```bash
# openrc-run version
serice iGotify status
```

Run the service in the foreground to get more debug information (Enter your variables)
```bash
export IGOTIFY_CLIENT_TOKEN=<TOKEN>
export GOTIFY_SERVER_URL="<GOTIFY_SERVER_URL>"
export ASPNETCORE_URLS="http://0.0.0.0:8681"
export ASPNETCORE_ENVIRONMENT=Production
/root/.dotnet/dotnet '/opt/iGotify/iGotify Notification Assist.dll'
```