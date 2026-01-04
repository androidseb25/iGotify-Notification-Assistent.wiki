# iGotify Notification Assistent

Welcome! Here you will find guides and documentation to get started with the iGotify Notification Assistent.

## What is iGotify?

iGotify is a small notification assistant that encrypts messages and triggers push notifications to iOS devices via Apple's APNs using the SecNtfy service.

It bridges [Gotify](https://gotify.net/) - a self-hosted push notification server - with iOS devices, allowing you to receive real-time notifications securely on your iPhone or iPad.

### Key Features

- End-to-end encrypted push notifications
- Seamless integration with Gotify
- Native iOS app with FaceID support
- Custom notification settings
- App and contact images for notifications (see note below)

> [!NOTE]
> App and contact images only work when **not** using a local instance, as the app cannot access internal Gotify URLs to fetch icons.

### Get the App

[![Download on the App Store](https://tools.applemediaservices.com/api/badges/download-on-the-app-store/black/en-us?size=350&releaseDate=1702425600)](https://apps.apple.com/app/igotify/id6473452512?itsct=apps_box_badge&itscg=30200)

or 

[AppStore Link](https://apps.apple.com/app/igotify/id6473452512)

### How it works

```mermaid
flowchart LR
    A[Gotify Server] -->|WebSocket| B[iGotify Assistant]
    B -->|HTTPS| C[SecNtfy Service]
    C -->|APNs| D[iOS Device]
```

1. **Gotify** receives a notification (e.g., from your server, automation, or app)
2. **iGotify Assistant** connects to Gotify via WebSocket and listens for new messages
3. When a message arrives, it encrypts and forwards it to **SecNtfy**
4. **SecNtfy** sends a push notification through Apple's **APNs** to your iOS device
5. The **iGotify app** receives and displays the notification

> [!NOTE]
> **Privacy at SecNtfy:** SecNtfy only stores anonymized data (such as device tokens). The payload (your actual notification content) is **never stored** - it is forwarded 1:1 to Apple's APNs and immediately discarded.

#### Understanding Tokens

iGotify uses multiple tokens to identify devices and connections:

| Token | Purpose |
|-------|---------|
| **NTFY-Device Token** | Unique identifier for your physical device (iPhone/iPad). Generated when you first register a device. |
| **Client Token** | Gotify client token. Generated for each Gotify instance you connect to. |

These tokens are stored in the iGotify Assistant database along with the Gotify URL for the WebSocket connection.

#### Multiple Instances & Accounts

**Adding a second Gotify account on the same device:**
- You receive a **new Client Token** from Gotify
- Your **NTFY-Device Token stays the same** (same physical device)
- In the database, your NTFY-Device Token appears twice - once for each Gotify client
- You'll receive notifications from both Gotify instances on the same device

**Multiple users (different devices):**
- Each device gets its **own unique NTFY-Device Token**
- Each user has their own Client Token(s) for their Gotify connection(s)
- Notifications are routed to the correct device based on the NTFY-Device Token

#### Local vs. External Instance

You can run iGotify in two modes:

| Mode | Description | Pros | Cons |
|------|-------------|------|------|
| **Local Instance** | The iOS app communicates directly with Gotify through your local network | Lower latency, no need to expose iGotify port (8681) externally | App/contact images don't work (app can't access internal Gotify URLs for icons) |
| **External Instance** | The iOS app communicates through the iGotify Assistant | App/contact images work, accessible from anywhere | Requires exposing port 8681, slightly higher latency |

> [!TIP]
> Use **local instance** if you primarily use iGotify within your home network and don't need app icons in notifications.
> Use **external instance** if you want full functionality including images, or need access from outside your network.

---

## Installation

### Docker

#### Prerequisites

- Docker and Docker Compose (latest version recommended)
- A `docker-compose.yaml` file

#### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `GOTIFY_DEFAULTUSER_PASS` | Password for the default user | - |
| `GOTIFY_URLS` | Gotify server URLs (e.g., `http://gotify` or `https://mygotify.domain.tld`) | - |
| `GOTIFY_CLIENT_TOKENS` | Client tokens from Gotify (e.g., `cXXXXXXXX`) | - |
| `SECNTFY_TOKENS` | SecNtfy tokens from the app (e.g., `NTFY-DEVICE-XXXXXX`) | - |
| `ENABLE_CONSOLE_LOG` | Enable/disable console logging | `true` |
| `ENABLE_SCALAR_UI` | Enable/disable the API endpoint page | `true` |

> [!NOTE]
> `GOTIFY_URLS`, `GOTIFY_CLIENT_TOKENS`, and `SECNTFY_TOKENS` are **only required** when Gotify and iGotify are **not** accessible via a public domain. If both services are available over a domain, these can be left empty.

> [!WARNING]
> If you set any of the three variables (`GOTIFY_URLS`, `GOTIFY_CLIENT_TOKENS`, `SECNTFY_TOKENS`), you must set **all three**. If any value is missing, the connection will fail.

#### Multiple Instances

You can configure multiple Gotify instances by separating values with a semicolon `;`:

```bash
GOTIFY_URLS='http://gotify;http://gotify2;http://gotify3'
GOTIFY_CLIENT_TOKENS='cXXXXXXXX1;cXXXXXXXX2;cXXXXXXXX3'
SECNTFY_TOKENS='NTFY-DEVICE-XXXXXX1;NTFY-DEVICE-XXXXXX2;NTFY-DEVICE-XXXXXX3'
```

> [!TIP]
> All configuration values are displayed in the iOS app after setup.

#### Environment File

Create a `.env` file in the same directory as your `docker-compose.yaml`:

```bash
# .env

# Required
GOTIFY_DEFAULTUSER_PASS=my-very-strong-password

# Connection settings (only required if NOT using a public domain)
# Examples for GOTIFY_URLS:
#   Internal: http://gotify (container name / local DNS)
#   External: https://mygotify.domain.tld
# For multiple instances, separate with semicolons
GOTIFY_URLS=
GOTIFY_CLIENT_TOKENS=
SECNTFY_TOKENS=

# Optional (write boolean values in single quotes)
ENABLE_CONSOLE_LOG='true'
ENABLE_SCALAR_UI='true'
```

> [!IMPORTANT]
> - Change the password to a secure one before starting the stack!
> - Make sure to set proper permissions: `chmod 600 .env`

#### Docker Compose

> [!NOTE]
> The iGotify port (`8681`) only needs to be exposed if you are **not** using a local instance in the iOS app setup. When using a local instance, the app communicates directly with Gotify and does not need external access to iGotify.

<details>
<summary><b>Standard</b></summary>

```yaml
services:
  gotify:
    container_name: gotify
    hostname: gotify
    image: gotify/server          # Uncomment correct server image
    # image: gotify/server-arm7
    # image: gotify/server-arm64
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    networks:
      - net
    ports:
      - "8680:80"
    volumes:
      - data:/app/data
    environment:
      GOTIFY_DEFAULTUSER_PASS: ${GOTIFY_DEFAULTUSER_PASS}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:80/health"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s

  igotify:
    container_name: igotify
    hostname: igotify
    image: ghcr.io/androidseb25/igotify-notification-assist
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    depends_on:
      gotify:
        condition: service_healthy
    networks:
      - net
    ports:
      - "8681:8080"
    volumes:
      - api-data:/app/data
    environment:
      GOTIFY_URLS: ${GOTIFY_URLS}
      GOTIFY_CLIENT_TOKENS: ${GOTIFY_CLIENT_TOKENS}
      SECNTFY_TOKENS: ${SECNTFY_TOKENS}
      ENABLE_CONSOLE_LOG: ${ENABLE_CONSOLE_LOG}
      ENABLE_SCALAR_UI: ${ENABLE_SCALAR_UI}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/Version"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s

networks:
  net:

volumes:
  data:
  api-data:
```

*Thanks to The_Think3r and @herrpandora*

</details>

<details>
<summary><b>With Traefik</b></summary>

```yaml
services:
  gotify:
    container_name: gotify
    hostname: gotify
    image: gotify/server
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    networks:
      - net
      - proxy
    ports:
      - "8680:80"
    volumes:
      - data:/app/data
    environment:
      GOTIFY_DEFAULTUSER_PASS: ${GOTIFY_DEFAULTUSER_PASS}
      GOTIFY_REGISTRATION: 'false'
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:80/health"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s
    labels:
      traefik.docker.network: proxy
      traefik.enable: "true"
      traefik.http.routers.gotify-secure.entrypoints: websecure
      traefik.http.routers.gotify-secure.middlewares: default@file
      traefik.http.routers.gotify-secure.rule: Host(`gotify.domain-name.de`)
      traefik.http.routers.gotify-secure.service: gotify
      traefik.http.routers.gotify-secure.tls: "true"
      traefik.http.routers.gotify-secure.tls.certresolver: http_resolver
      traefik.http.routers.gotify.entrypoints: web
      traefik.http.routers.gotify.rule: Host(`gotify.domain-name.de`)
      traefik.http.services.gotify.loadbalancer.server.port: "80"

  igotify:
    container_name: igotify
    hostname: igotify
    image: ghcr.io/androidseb25/igotify-notification-assist
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    depends_on:
      gotify:
        condition: service_healthy
    networks:
      - net
      - proxy
    ports:
      - "8681:8080"
    volumes:
      - api-data:/app/data
    environment:
      GOTIFY_URLS: ${GOTIFY_URLS}
      GOTIFY_CLIENT_TOKENS: ${GOTIFY_CLIENT_TOKENS}
      SECNTFY_TOKENS: ${SECNTFY_TOKENS}
      ENABLE_CONSOLE_LOG: ${ENABLE_CONSOLE_LOG}
      ENABLE_SCALAR_UI: ${ENABLE_SCALAR_UI}
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/Version"]
      interval: 5s
      timeout: 3s
      retries: 5
      start_period: 10s
    labels:
      traefik.docker.network: proxy
      traefik.enable: "true"
      traefik.http.routers.igotify-secure.entrypoints: websecure
      traefik.http.routers.igotify-secure.middlewares: default@file
      traefik.http.routers.igotify-secure.rule: Host(`igotify.domain-name.de`)
      traefik.http.routers.igotify-secure.service: igotify
      traefik.http.routers.igotify-secure.tls: "true"
      traefik.http.routers.igotify-secure.tls.certresolver: http_resolver
      traefik.http.routers.igotify.entrypoints: web
      traefik.http.routers.igotify.rule: Host(`igotify.domain-name.de`)
      traefik.http.services.igotify.loadbalancer.server.port: "8080"

networks:
  net:
  proxy:
    external: true

volumes:
  data:
  api-data:
```

*Thanks to @majo1989*

</details>

#### Starting

```bash
docker compose up -d
```

---

### Linux Service

You can run the assistant as a service on any Linux distribution using the install script.

> [!NOTE]
> Thanks to @nicedevil007 for writing the original installation guide.

> [!WARNING]
> After updating your distribution, check if the iGotify service is running.

#### Supported Distributions

| Distribution | Package Manager | Init System |
|--------------|-----------------|-------------|
| Debian / Ubuntu | apt | systemd |
| RHEL / CentOS / Fedora | dnf / yum | systemd |
| Arch Linux | pacman | systemd |
| Alpine | apk | OpenRC |

#### Installation

Run the following command as root:

```bash
curl -sSL https://raw.githubusercontent.com/androidseb25/iGotify-Notification-Assistent/main/install.sh | sudo bash
```

> [!WARNING]
> Never run scripts from the internet without reviewing them first. Download and inspect the script before execution:

```bash
curl -sSL https://raw.githubusercontent.com/androidseb25/iGotify-Notification-Assistent/main/install.sh -o install.sh
less install.sh  # Review the script
chmod +x install.sh
sudo ./install.sh
```

#### Uninstallation

To remove iGotify, run:

```bash
curl -sSL https://raw.githubusercontent.com/androidseb25/iGotify-Notification-Assistent/main/install.sh | sudo bash -s -- --uninstall
```

Or if you have the script locally:

```bash
sudo ./install.sh --uninstall
```

#### Check Status

```bash
# Systemd
systemctl status iGotify

# OpenRC
service iGotify status
```

#### Debugging

```bash
# Check dotnet version (must be 10.x)
dotnet --version

# Run in foreground for more debug info
export ASPNETCORE_URLS="http://0.0.0.0:8681"
export ASPNETCORE_ENVIRONMENT=Production
dotnet '/opt/iGotify/iGotify Notification Assist.dll'
```

---

## Reverse Proxy

If you're running iGotify behind a reverse proxy, you may need additional configuration.

### NGINX Proxy Manager

If you have problems with incoming notifications, add these options under "Advanced Settings":

```nginx
proxy_set_header   Host $http_host;
proxy_connect_timeout   1m;
proxy_send_timeout      1m;
proxy_read_timeout      1m;
```

> [!IMPORTANT]
> Do **not** check the boxes "HTTP/2 Support" and "HSTS enabled".

*Thanks to @TBT-TBT*

---

## First Start

After installation, open the iGotify app on your iOS device.

### Step 1: Welcome to iGotify

On the first start, you'll see the welcome screen. Tap the button to continue with the setup.

<a href="https://raw.githubusercontent.com/androidseb25/iGotify-Notification-Assistent/refs/heads/main/images/01.png"><img src="https://raw.githubusercontent.com/androidseb25/iGotify-Notification-Assistent/refs/heads/main/images/01.png" width="250"></a>

### Step 2: Enter Server URLs

Enter your server URLs in the corresponding fields:

- **Gotify Server URL** - Your Gotify server address (e.g., `https://gotify.domain.tld`)
- **iGotify Assistant URL** - Your iGotify assistant address (e.g., `https://igotify.domain.tld`)

> [!TIP]
> If your server uses a non-standard port, enter it in the dedicated port field instead of including it in the URL.

<a href="https://raw.githubusercontent.com/androidseb25/iGotify-Notification-Assistent/refs/heads/main/images/02.png"><img src="https://raw.githubusercontent.com/androidseb25/iGotify-Notification-Assistent/refs/heads/main/images/02.png" width="250"></a>

After the URL validation is complete, enter your Gotify login credentials.

### Step 3: Done!

If everything is configured correctly, you're logged in and ready to receive notifications.

<a href="https://raw.githubusercontent.com/androidseb25/iGotify-Notification-Assistent/refs/heads/main/images/03.png"><img src="https://raw.githubusercontent.com/androidseb25/iGotify-Notification-Assistent/refs/heads/main/images/03.png" width="250"></a>

You will now receive background notifications whenever Gotify receives a message.

---

## Roadmap

| Status | Feature | Issue |
|--------|---------|-------|
| 📝 Planned 202X | macOS Native Application | [#47](https://github.com/androidseb25/iGotify-Notification-Assistent/issues/47) |
| 📝 Planned 2026 | Add Message Extras support | [#139](https://github.com/androidseb25/iGotify-Notification-Assistent/issues/139) |
| 📝 Planned 2026 | Custom sound and vibration | [#141](https://github.com/androidseb25/iGotify-Notification-Assistent/issues/141) |
| 📝 Planned 2026 | Show Expanded Notification in View | [#163](https://github.com/androidseb25/iGotify-Notification-Assistent/issues/163) |
| 📝 Planned 2026 | Show more Messages via filter | [#191](https://github.com/androidseb25/iGotify-Notification-Assistent/issues/191) |

---

## Contributing

Want to help or found a bug?

Read the [Contributing Guide](https://github.com/androidseb25/iGotify-Notification-Assistent/src/branch/main/CONTRIBUTING.md).

---

## References

### YouTube

- **RPICloud** (German): [iGotify Installation](https://www.youtube.com/watch?v=hKlHL4wGgpY)

### Blog Articles

- **Gotify on Proxmox 8.1** with iGotify setup: [homelab.casaursus.net](https://homelab.casaursus.net/proxmox-notifications/) *(Thanks to @nallej)*

---

*Created a tutorial or review? Open an issue with the title `[REFERENCE] <TITLE>` and the URL.*