# iGotify Notification Assistent - Service

You can run the Assistent as an service under any linux distribution.

## Let's get started

1. Download and install dotnet on your system

```bash
curl -sSL https://dot.net/v1/dotnet-install.sh | bash /dev/stdin -c 8.0
```

2. Add dotnet to `$PATH`
   
```bash
echo 'export DOTNET_ROOT=$HOME/.dotnet' >> ~/.bashrc
echo 'export PATH=$PATH:$HOME/.dotnet' >> ~/.bashrc
source ~/.bashrc
```

3. close the terminal connection and reestablish it that you have dotnet in your knowing execution commands

4. check the dotnet version

```bash
dotnet --version
```

5. download the latest binary source from GitHub and choose the correct architecture

```bash
RELEASE=$(curl -s https://api.github.com/repos/androidseb25/iGotify-Notification-Assistent/releases/latest | grep "tag_name" | awk '{print substr($2, 3, length($2)-4) }')
wget https://github.com/androidseb25/iGotify-Notification-Assistent/releases/download/v$RELEASE/iGotify-Notification-Service-amd64-v$RELEASE.zip
```

6. unzip the binaries

```bash
unzip iGotify-Notification-Service-amd64-v$RELEASE.zip
```

7. get the current path of dotnet for ExecStart of the service

```bash
which dotnet
```

8. create a systemd service on your system

```bash
nano /etc/systemd/system/iGotify.service
````

9. paste the follwoing content in the service and add the correct environments

```bash
[Unit]
Description=iGotify

[Service]
WorkingDirectory=<PATH_TO_THE_BINARIES>
ExecStart=<PATH_TO_DOTNET> '<PATH_TO_THE_BINARIES>/iGotify Notification Assist.dll'
Restart=always
RestartSec=10
KillSignal=SIGINT
SyslogIdentifier=log.igotify
#User=root
Environment="ASPNETCORE_ENVIRONMENT=Production"
Environment="IGOTIFY_CLIENT_TOKEN=<CLIENT_TOKEN>"      # create a client in gotify an add here the client token
Environment="GOTIFY_SERVER_URL=http://127.0.0.1:8680"  # gotify server url 
Environment="ASPNETCORE_URLS=http://0.0.0.0:8681"
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
```

10. start the service

```bash
sudo systemctl start iGotify
```

11. enable the service directly on boot

```bash
sudo systemctl enable iGotify
```

12. run the following command to add changes on the file

```bash
systemctl daemon-reload
```

13. check if the service is correctly running without any errors

```bash
sudo systemctl status iGotify
```

14. Done. iGotify Notification Assistent is now running on your system.