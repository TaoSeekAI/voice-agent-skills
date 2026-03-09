# Cloud Server Deployment (Alibaba Cloud ECS)

Patterns for deploying a Rust voice agent stack on a Chinese cloud server.

## Architecture

```
┌─────────────── ECS Server ──────────────┐
│ Docker: LiveKit (7880) + MySQL (3306)   │
│ Systemd: UserAgent axum_server (8080)   │
│ Systemd: Token Server (8090)            │
└─────────────────────────────────────────┘
```

## Cross-Compile Pipeline

```bash
# 1. Cross-compile on Mac/Linux (x86_64 target)
CROSS_CONTAINER_ENGINE_NO_BUILDKIT=1 \
  cross build --release --target x86_64-unknown-linux-gnu --bin axum_server

# 2. Upload binary + resources
scp target/x86_64-unknown-linux-gnu/release/axum_server root@<YOUR_SERVER_IP>:/opt/voice-agent/
scp -r resources/ doc/ root@<YOUR_SERVER_IP>:/opt/voice-agent/

# 3. Create systemd service
# /etc/systemd/system/useragent.service
# [Service]
# WorkingDirectory=/opt/voice-agent
# EnvironmentFile=/opt/voice-agent/.env
# ExecStart=/opt/voice-agent/axum_server
```

## Docker Hub Blocked in China

See [livekit-deployment.md](livekit-deployment.md) for the `docker save | scp | docker load` workaround.

**Key**: Always `--platform linux/amd64` when pulling on Apple Silicon.

## cross-rs GCC 9 memcmp Bug

See [cross-compilation.md](cross-compilation.md) for the Cross.toml pre-build fix.

## OrbStack + macOS Sleep

**Problem**: `cross build` fails mid-compile with `Cannot connect to Docker daemon`.

**Cause**: OrbStack stops when macOS sleeps.

**Fix**: Run `caffeinate -s` in another terminal during long builds.

## UserAgent Resource Files

**Symptom**: `CostTracker: No such file or directory (os error 2)` on startup.

**Cause**: UserAgent reads `resources/pricing.json` from relative path. Bare-metal deployment doesn't have these files.

**Fix**: Upload resource directories and ensure `WorkingDirectory` in systemd points to them:
```bash
scp -r resources/ doc/ root@<YOUR_SERVER_IP>:/opt/voice-agent/
mkdir -p /opt/voice-agent/data/cost_tracking
```

## MySQL Port Exposure

If MySQL runs in Docker but UserAgent runs on host (systemd), MySQL port must be exposed:

```yaml
# docker-compose.yml
services:
  mysql:
    ports:
      - "3306:3306"  # Expose to host
```

Use `127.0.0.1:3306` in connection string (not `localhost` — IPv6 trap).

## Docker Volume Permissions

**Symptom**: `SqliteError: unable to open database file`

**Cause**: Volume mounted as root, but container runs as non-root user.

**Fix**:
```bash
docker run --rm -u root -v myvolume:/data <image> \
  sh -c 'chown -R 1001:1001 /data'
```

## aliyun-oss-rust-sdk API Change

**Symptom**: `Result<(), OssError> is not a future`

**Fix**: Newer version made `pub_object_from_buffer` synchronous. Remove `.await`.
