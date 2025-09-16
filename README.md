# rustdesk-server Installation Guide

rustdesk-server is a free and open-source remote desktop. RustDesk provides open source remote desktop infrastructure

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Supported Operating Systems](#supported-operating-systems)
3. [Installation](#installation)
4. [Configuration](#configuration)
5. [Service Management](#service-management)
6. [Troubleshooting](#troubleshooting)
7. [Security Considerations](#security-considerations)
8. [Performance Tuning](#performance-tuning)
9. [Backup and Restore](#backup-and-restore)
10. [System Requirements](#system-requirements)
11. [Support](#support)
12. [Contributing](#contributing)
13. [License](#license)
14. [Acknowledgments](#acknowledgments)
15. [Version History](#version-history)
16. [Appendices](#appendices)

## 1. Prerequisites

- **Hardware Requirements**:
  - CPU: 2+ cores
  - RAM: 1GB minimum
  - Storage: 5GB for relay
  - Network: Custom protocol
- **Operating System**: 
  - Linux: Any modern distribution (RHEL, Debian, Ubuntu, CentOS, Fedora, Arch, Alpine, openSUSE)
  - macOS: 10.14+ (Mojave or newer)
  - Windows: Windows Server 2016+ or Windows 10
  - FreeBSD: 11.0+
- **Network Requirements**:
  - Port 21115 (default rustdesk-server port)
  - Relay on 21116-21117
- **Dependencies**:
  - See official documentation for specific requirements
- **System Access**: root or sudo privileges required


## 2. Supported Operating Systems

This guide supports installation on:
- RHEL 8/9 and derivatives (CentOS Stream, Rocky Linux, AlmaLinux)
- Debian 11/12
- Ubuntu 20.04/22.04/24.04 LTS
- Arch Linux (rolling release)
- Alpine Linux 3.18+
- openSUSE Leap 15.5+ / Tumbleweed
- SUSE Linux Enterprise Server (SLES) 15+
- macOS 12+ (Monterey and later) 
- FreeBSD 13+
- Windows 10/11/Server 2019+ (where applicable)

## 3. Installation

### RHEL/CentOS/Rocky Linux/AlmaLinux

```bash
# Install EPEL repository if needed
sudo dnf install -y epel-release

# Install rustdesk-server
sudo dnf install -y rustdesk_server

# Enable and start service
sudo systemctl enable --now rustdesk-server

# Configure firewall
sudo firewall-cmd --permanent --add-port=21115/tcp
sudo firewall-cmd --reload

# Verify installation
rustdesk-server --version
```

### Debian/Ubuntu

```bash
# Update package index
sudo apt update

# Install rustdesk-server
sudo apt install -y rustdesk_server

# Enable and start service
sudo systemctl enable --now rustdesk-server

# Configure firewall
sudo ufw allow 21115

# Verify installation
rustdesk-server --version
```

### Arch Linux

```bash
# Install rustdesk-server
sudo pacman -S rustdesk_server

# Enable and start service
sudo systemctl enable --now rustdesk-server

# Verify installation
rustdesk-server --version
```

### Alpine Linux

```bash
# Install rustdesk-server
apk add --no-cache rustdesk_server

# Enable and start service
rc-update add rustdesk-server default
rc-service rustdesk-server start

# Verify installation
rustdesk-server --version
```

### openSUSE/SLES

```bash
# Install rustdesk-server
sudo zypper install -y rustdesk_server

# Enable and start service
sudo systemctl enable --now rustdesk-server

# Configure firewall
sudo firewall-cmd --permanent --add-port=21115/tcp
sudo firewall-cmd --reload

# Verify installation
rustdesk-server --version
```

### macOS

```bash
# Using Homebrew
brew install rustdesk_server

# Start service
brew services start rustdesk_server

# Verify installation
rustdesk-server --version
```

### FreeBSD

```bash
# Using pkg
pkg install rustdesk_server

# Enable in rc.conf
echo 'rustdesk-server_enable="YES"' >> /etc/rc.conf

# Start service
service rustdesk-server start

# Verify installation
rustdesk-server --version
```

### Windows

```bash
# Using Chocolatey
choco install rustdesk_server

# Or using Scoop
scoop install rustdesk_server

# Verify installation
rustdesk-server --version
```

## Initial Configuration

### Basic Configuration

```bash
# Create configuration directory
sudo mkdir -p /etc/rustdesk_server

# Set up basic configuration
# See official documentation for detailed configuration options

# Test configuration
rustdesk-server --version
```

## 5. Service Management

### systemd (RHEL, Debian, Ubuntu, Arch, openSUSE)

```bash
# Enable service
sudo systemctl enable rustdesk-server

# Start service
sudo systemctl start rustdesk-server

# Stop service
sudo systemctl stop rustdesk-server

# Restart service
sudo systemctl restart rustdesk-server

# Check status
sudo systemctl status rustdesk-server

# View logs
sudo journalctl -u rustdesk-server -f
```

### OpenRC (Alpine Linux)

```bash
# Enable service
rc-update add rustdesk-server default

# Start service
rc-service rustdesk-server start

# Stop service
rc-service rustdesk-server stop

# Restart service
rc-service rustdesk-server restart

# Check status
rc-service rustdesk-server status
```

### rc.d (FreeBSD)

```bash
# Enable in /etc/rc.conf
echo 'rustdesk-server_enable="YES"' >> /etc/rc.conf

# Start service
service rustdesk-server start

# Stop service
service rustdesk-server stop

# Restart service
service rustdesk-server restart

# Check status
service rustdesk-server status
```

### launchd (macOS)

```bash
# Using Homebrew services
brew services start rustdesk_server
brew services stop rustdesk_server
brew services restart rustdesk_server

# Check status
brew services list | grep rustdesk_server
```

### Windows Service Manager

```powershell
# Start service
net start rustdesk-server

# Stop service
net stop rustdesk-server

# Using PowerShell
Start-Service rustdesk-server
Stop-Service rustdesk-server
Restart-Service rustdesk-server

# Check status
Get-Service rustdesk-server
```

## Advanced Configuration

See the official documentation for advanced configuration options.

## Reverse Proxy Setup

### nginx Configuration

```nginx
upstream rustdesk_server_backend {
    server 127.0.0.1:21115;
}

server {
    listen 80;
    server_name rustdesk_server.example.com;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name rustdesk_server.example.com;

    ssl_certificate /etc/ssl/certs/rustdesk_server.example.com.crt;
    ssl_certificate_key /etc/ssl/private/rustdesk_server.example.com.key;

    location / {
        proxy_pass http://rustdesk_server_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Apache Configuration

```apache
<VirtualHost *:80>
    ServerName rustdesk_server.example.com
    Redirect permanent / https://rustdesk_server.example.com/
</VirtualHost>

<VirtualHost *:443>
    ServerName rustdesk_server.example.com
    
    SSLEngine on
    SSLCertificateFile /etc/ssl/certs/rustdesk_server.example.com.crt
    SSLCertificateKeyFile /etc/ssl/private/rustdesk_server.example.com.key
    
    ProxyRequests Off
    ProxyPreserveHost On
    
    ProxyPass / http://127.0.0.1:21115/
    ProxyPassReverse / http://127.0.0.1:21115/
</VirtualHost>
```

### HAProxy Configuration

```haproxy
frontend rustdesk_server_frontend
    bind *:80
    bind *:443 ssl crt /etc/ssl/certs/rustdesk_server.pem
    redirect scheme https if !{ ssl_fc }
    default_backend rustdesk_server_backend

backend rustdesk_server_backend
    balance roundrobin
    server rustdesk_server1 127.0.0.1:21115 check
```

## Security Configuration

### Basic Security Setup

```bash
# Set appropriate permissions
sudo chown -R rustdesk_server:rustdesk_server /etc/rustdesk_server
sudo chmod 750 /etc/rustdesk_server

# Configure firewall
sudo firewall-cmd --permanent --add-port=21115/tcp
sudo firewall-cmd --reload

# Enable SELinux policies (if applicable)
sudo setsebool -P httpd_can_network_connect on
```

## Database Setup

See official documentation for database configuration requirements.

## Performance Optimization

### System Tuning

```bash
# Basic system tuning
echo 'net.core.somaxconn = 65535' | sudo tee -a /etc/sysctl.conf
echo 'net.ipv4.tcp_max_syn_backlog = 65535' | sudo tee -a /etc/sysctl.conf
sudo sysctl -p
```

## Monitoring

### Basic Monitoring

```bash
# Check service status
sudo systemctl status rustdesk-server

# View logs
sudo journalctl -u rustdesk-server -f

# Monitor resource usage
top -p $(pgrep rustdesk_server)
```

## 9. Backup and Restore

### Backup Script

```bash
#!/bin/bash
# Basic backup script
BACKUP_DIR="/backup/rustdesk_server"
DATE=$(date +%Y%m%d_%H%M%S)

mkdir -p "$BACKUP_DIR"
tar -czf "$BACKUP_DIR/rustdesk_server-backup-$DATE.tar.gz" /etc/rustdesk_server /var/lib/rustdesk_server

echo "Backup completed: $BACKUP_DIR/rustdesk_server-backup-$DATE.tar.gz"
```

### Restore Procedure

```bash
# Stop service
sudo systemctl stop rustdesk-server

# Restore from backup
tar -xzf /backup/rustdesk_server/rustdesk_server-backup-*.tar.gz -C /

# Start service
sudo systemctl start rustdesk-server
```

## 6. Troubleshooting

### Common Issues

1. **Service won't start**:
```bash
# Check logs
sudo journalctl -u rustdesk-server -n 100
sudo tail -f /var/log/rustdesk_server/rustdesk_server.log

# Check configuration
rustdesk-server --version

# Check permissions
ls -la /etc/rustdesk_server
```

2. **Connection issues**:
```bash
# Check if service is listening
sudo ss -tlnp | grep 21115

# Test connectivity
telnet localhost 21115

# Check firewall
sudo firewall-cmd --list-all
```

3. **Performance issues**:
```bash
# Check resource usage
top -p $(pgrep rustdesk_server)

# Check disk I/O
iotop -p $(pgrep rustdesk_server)

# Check connections
ss -an | grep 21115
```

## Integration Examples

### Docker Compose Example

```yaml
version: '3.8'
services:
  rustdesk_server:
    image: rustdesk_server:latest
    ports:
      - "21115:21115"
    volumes:
      - ./config:/etc/rustdesk_server
      - ./data:/var/lib/rustdesk_server
    restart: unless-stopped
```

## Maintenance

### Update Procedures

```bash
# RHEL/CentOS/Rocky/AlmaLinux
sudo dnf update rustdesk_server

# Debian/Ubuntu
sudo apt update && sudo apt upgrade rustdesk_server

# Arch Linux
sudo pacman -Syu rustdesk_server

# Alpine Linux
apk update && apk upgrade rustdesk_server

# openSUSE
sudo zypper update rustdesk_server

# FreeBSD
pkg update && pkg upgrade rustdesk_server

# Always backup before updates
tar -czf /backup/rustdesk_server-pre-update-$(date +%Y%m%d).tar.gz /etc/rustdesk_server

# Restart after updates
sudo systemctl restart rustdesk-server
```

### Regular Maintenance

```bash
# Log rotation
sudo logrotate -f /etc/logrotate.d/rustdesk_server

# Clean old logs
find /var/log/rustdesk_server -name "*.log" -mtime +30 -delete

# Check disk usage
du -sh /var/lib/rustdesk_server
```

## Additional Resources

- Official Documentation: https://docs.rustdesk_server.org/
- GitHub Repository: https://github.com/rustdesk_server/rustdesk_server
- Community Forum: https://forum.rustdesk_server.org/
- Best Practices Guide: https://docs.rustdesk_server.org/best-practices

---

**Note:** This guide is part of the [HowToMgr](https://howtomgr.github.io) collection. Always refer to official documentation for the most up-to-date information.
