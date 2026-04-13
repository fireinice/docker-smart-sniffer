# Docker Smart Sniffer

A lightweight, Dockerized agent for monitoring disk SMART data based on [DAB-LABS/smart-sniffer](https://github.com/DAB-LABS/smart-sniffer), it will automatically detects your system's physical disks (SATA and NVMe) and generates a tailored Docker Compose configuration with the minimum required security capabilities. 

## Features

- **Auto-Detection**: Automatically identifies all physical disks and maps them to the container.
- **Smart Security**: Only requests necessary Linux capabilities (`SYS_RAWIO` for SATA, `SYS_ADMIN` for NVMe) instead of running in full privileged mode.
- **Multi-Arch Support**: Supports both `amd64` and `arm64` architectures.
- **mDNS Discovery**: Optimized for auto-discovery (e.g., within Home Assistant) using host networking.
- **Configurable**: Easily adjust scan intervals, ports, and authentication tokens.

## Quick Start

The easiest way to get started is to use the provided generation script, which scans your hardware and creates a `docker-compose.yaml` file for you.

### 1. Generate Configuration

Run the generation script. You can optionally pass environment variables to customize the configuration:

```bash
# Default generation
chmod +x gen_service.sh
./gen_service.sh

# Or with custom settings
PORT=9099 INTERVAL=30s TOKEN=your_secret_token AGENT_HOSTNAME=my-custom-agent ./gen_service.sh
```

### 2. Deploy

Once the `docker-compose.yaml` is generated, start the service:

```bash
docker compose up -d --build
```

## Configuration

The following environment variables can be set during generation or modified directly in the generated `docker-compose.yaml`:

| Variable | Default | Description |
| :--- | :--- | :--- |
| `PORT` | `9099` | The port the agent will listen on. |
| `INTERVAL` | `60s` | How often the agent scans disk health. |
| `TOKEN` | *(None)* | Optional authentication token for the agent. |
| `AGENT_HOSTNAME` | `smart-agent-XXXXX` | Custom hostname for the container (randomly generated if unset). |

## How it Works

1.  **Hardware Scanning**: `gen_service.sh` uses `lsblk` to find all physical disks.
2.  **Capability Mapping**:
	- If **SATA** disks are found, it adds `SYS_RAWIO`.
	- If **NVMe** disks are found, it adds `SYS_ADMIN`.
3.  **Binary Provisioning**: The `Dockerfile` uses `download.sh` to fetch the latest specialized `smart-agent` binary from [DAB-LABS/smart-sniffer](https://github.com/DAB-LABS/smart-sniffer).
