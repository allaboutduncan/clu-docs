---
description: How to enable and configure automated background folder monitoring in Docker.
---

# Monitoring Setup

Folder Monitoring runs as an isolated background process to ensure continuous file processing without degrading web interface responsiveness.

## Docker Compose Configuration

Folder monitoring needs a volume for incoming files. Make sure your `docker-compose.yaml` mounts one:

```yaml linenums="1"
version: '3.9'
services:
    comic-utils:
        image: allaboutduncan/comic-utils-web:latest
        container_name: clu
        logging:
            driver: "json-file"
            options:
                max-size: '20m'
                max-file: '3'
        restart: always
        ports:
            - '5577:5577'
        volumes:
            - "/path/to/local/config:/config"
            - "/path/to/local/cache:/cache"
            # Main comic library (/data is the default, not a requirement)
            - "/e/Comics:/data"
            # Secondary volume for incoming downloads
            - "/f/Downloads:/downloads"
        environment:
            - FLASK_ENV=production
```

Key configuration points:

- **Secondary Volume Mount** (e.g. `"/f/Downloads:/downloads"`): Mounts your download client's destination directory into the container.

!!! info "`MONITOR=yes` is no longer used"
    Since v7.0, monitoring is switched on and off in the app, not with an environment variable. If your compose file still sets `MONITOR`, you can remove it.

## Directory Configuration (WATCH & TARGET)

Open **Settings → Files → Folder Monitoring** in the CLU web interface. Turn on **Enable Folder Monitoring** and assign your directory paths:

![Folder Monitoring Configuration](../../assets/monitor/monitor01.png){: .center-image }
/// caption
Folder Monitoring Configuration in Settings
///

- **WATCH Folder**: The incoming directory monitored for new files. Download clients should deposit completed downloads here.
- **TARGET Folder**: The destination directory where files are moved once unpacked, converted, and renamed. This can be your main `/data` library or an intermediate staging folder.

!!! tip "Directory Placement"
    Keep your **WATCH** folder outside `/data`. Storing raw incoming downloads in a separate folder prevents incomplete or temporary download files from appearing in your active comic collection.
