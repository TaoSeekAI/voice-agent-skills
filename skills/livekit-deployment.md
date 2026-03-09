# LiveKit Public Cloud Deployment

How to deploy LiveKit on a public cloud server and connect remote clients.

## Critical: node_ip Configuration

**Symptom**: Client connects to LiveKit HTTP (port 7880) successfully, but WebRTC connection times out with `wait_pc_connection timed out`.

**Root Cause**: `--dev` mode doesn't know the server's public IP. WebRTC SDP negotiation returns the container's internal IP (e.g., 172.x.x.x). Remote clients can't reach it.

**Solution**: Create a `livekit.yaml` config file:

```yaml
port: 7880
rtc:
  tcp_port: 7881
  port_range_start: 7882
  port_range_end: 7882
  use_external_ip: false
  node_ip: <YOUR_ECS_IP>  # Your server's public IP
keys:
  devkey: secret  # Change in production
```

Docker Compose:
```yaml
services:
  livekit:
    image: livekit/livekit-server:latest
    command: --config /etc/livekit.yaml --bind 0.0.0.0
    ports:
      - "7880:7880"
      - "7881:7881"
      - "7882:7882/udp"
    volumes:
      - ./livekit.yaml:/etc/livekit.yaml:ro
```

## Docker Hub Blocked in China

**Problem**: `docker pull` times out for all Docker Hub images. Chinese mirrors (Tencent Cloud, etc.) are also unreliable.

**Solution**: Pull locally, then transfer:
```bash
# On your local machine (outside China)
docker pull --platform linux/amd64 livekit/livekit-server:latest
docker save livekit/livekit-server:latest | gzip > livekit.tar.gz

# Transfer to server
scp livekit.tar.gz user@<YOUR_ECS_IP>:/tmp/
ssh user@<YOUR_ECS_IP> "docker load < /tmp/livekit.tar.gz"
```

**Important**: On Apple Silicon Mac, always specify `--platform linux/amd64` — default pulls arm64 which won't run on x86 servers.

## Token Server

Clients need a JWT to join LiveKit rooms. Run a lightweight token server:

```
POST /api/token
Body: {"device_id": "phone-001", "room": "iot-main"}
Response: {"token": "eyJ...", "url": "ws://<YOUR_ECS_IP>:7880"}
```

Each participant MUST have a unique `device_id` (used as LiveKit identity). Duplicate identities cause disconnection of the previous session.

## Firewall Ports

| Port | Protocol | Purpose |
|------|----------|---------|
| 7880 | TCP | LiveKit signaling (WebSocket) |
| 7881 | TCP | WebRTC TCP fallback |
| 7882 | UDP | WebRTC media (RTP) |

All three must be open in your cloud security group.
