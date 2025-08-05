# VM2 - Target (RDX Project)

This VM is configured as a vulnerable machine for the RDX (Responsive Detection and eXecution) project.

## Tools Installed
- Snort (Intrusion Detection System)
- Filebeat (Log forwarder)
- Cowrie (SSH honeypot)
- Apache2 (For web server simulation)

## Setup Instructions

### 1. Update System
```bash
sudo apt update && sudo apt upgrade -y
```

### 2. Install Snort
```bash
chmod +x install_snort.sh
./install_snort.sh
```

### 3. Install Filebeat
```bash
chmod +x install_filebeat.sh
./install_filebeat.sh
```

### 4. Install Cowrie
```bash
chmod +x install_cowrie.sh
./install_cowrie.sh
```

### 5. Start Services
```bash
sudo systemctl start filebeat
/opt/cowrie/bin/cowrie start
```
