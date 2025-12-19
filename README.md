# 🚀 DataHaven Local DevNet Setup Guide

**Complete beginner-friendly guide to running a DataHaven decentralized storage network on Ubuntu 24.04**

[![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-orange)](https://ubuntu.com/)
[![Docker](https://img.shields.io/badge/Docker-Required-blue)](https://docker.com/)
[![Node.js](https://img.shields.io/badge/Node.js-24.x-green)](https://nodejs.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow)](LICENSE)

---

## 📖 About This Guide

This repository contains a **complete, step-by-step guide** to setting up a DataHaven local development network (devnet) on Ubuntu 24.04. Whether you're new to blockchain, Docker, or Linux - this guide explains everything from scratch!

### 🎯 What You'll Learn

- 🐳 **Docker & Containerization** - Understanding containers and orchestration
- 🦀 **Rust Development Environment** - Setting up Rust toolchain
- 📦 **Node.js & Package Management** - Modern JavaScript development
- 🗄️ **PostgreSQL Database** - Database setup and management
- 🔗 **Blockchain Technology** - Running a full storage blockchain
- 🏗️ **Multi-Service Architecture** - Deploying complex applications

### 🌟 What You'll Get

By the end of this guide, you'll have:
- ✅ **7-container production-grade network** running locally
- ✅ **Decentralized storage blockchain** with EVM compatibility
- ✅ **API backend** for file operations
- ✅ **Complete development environment** for Web3 apps

---

## 📋 Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Quick Start](#quick-start)
4. [Detailed Setup](#detailed-setup)
5. [Verification](#verification)
6. [Usage](#usage)
7. [Troubleshooting](#troubleshooting)
8. [What's Running](#whats-running)
9. [Next Steps](#next-steps)
10. [Contributing](#contributing)

---

## 🎯 Overview

### What is DataHaven?

**DataHaven** is a decentralized storage network built on blockchain technology. Think of it as:
- 📁 **Decentralized Dropbox** - Store files across multiple nodes
- 🔐 **Blockchain-secured** - Cryptographically verified storage
- 🌐 **EVM-compatible** - Deploy Ethereum smart contracts
- 🚀 **Developer-friendly** - Easy-to-use SDK and APIs

### Architecture

Your local devnet includes:

```
DataHaven Network (7 Containers)
├── Backup Storage Provider (BSP)    - Port 9666
├── Main Storage Provider 1 (MSP-1)  - Port 9777
├── Main Storage Provider 2 (MSP-2)  - Port 9778
├── User Node                        - Port 9888
├── Fisherman (Validator)            - Port 9999
├── Backend API                      - Port 8080
└── PostgreSQL Database              - Port 5432
```

---

## 📦 Prerequisites

### System Requirements

- **OS:** Ubuntu 24.04 LTS (or similar Debian-based)
- **CPU:** 2+ cores
- **RAM:** 4 GB minimum, 8 GB recommended
- **Disk:** 20 GB free space
- **Internet:** Stable connection

### Required Software

All will be installed during setup:
- Docker & Docker Compose
- Node.js 24.x
- pnpm (package manager)
- Rust 1.86+
- PostgreSQL 16+
- Diesel CLI

**📚 Detailed installation guide:** [PREREQUISITES.md](PREREQUISITES.md)

---

## ⚡ Quick Start

### For Experienced Users

```bash
# 1. Install prerequisites (takes ~30 minutes)
./scripts/install-prerequisites.sh

# 2. Clone DataHaven repository
git clone https://github.com/Moonsong-Labs/storage-hub.git
cd storage-hub/test

# 3. Install dependencies
pnpm i

# 4. Pull Docker images
docker pull --platform linux/amd64 moonsonglabs/storage-hub:latest
docker tag moonsonglabs/storage-hub:latest storage-hub:local
docker pull --platform linux/amd64 moonsonglabs/storage-hub-msp-backend:latest
docker tag moonsonglabs/storage-hub-msp-backend:latest sh-msp-backend:local

# 5. Start the devnet
pnpm docker:start:solochain-evm:initialised
```

**✅ Done!** Your DataHaven network is running!

---

## 📚 Detailed Setup

### For Complete Beginners

Follow our comprehensive step-by-step guide:

1. **[Prerequisites Installation](PREREQUISITES.md)** - Install all required tools
2. **[Docker Setup](DOCKER_EXPLAINED.md)** - Understanding Docker concepts
3. **[DataHaven Setup](SETUP_GUIDE.md)** - Complete installation walkthrough
4. **[Troubleshooting](TROUBLESHOOTING.md)** - Common issues and solutions

**⏱️ Time Required:** 1-2 hours (mostly automated)

---

## ✅ Verification

After starting the devnet, verify everything is working:

### Check Running Containers

```bash
docker ps
```

**Expected:** 7 containers running

### Test Blockchain RPC

```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"id":1,"jsonrpc":"2.0","method":"system_chain"}' \
  http://localhost:9666
```

**Expected:** `{"jsonrpc":"2.0","id":1,"result":"Storage Hub Solochain EVM Dev"}`

### Test Backend API

```bash
curl http://localhost:8080/health
```

**Expected:** `{"status":"healthy",...}`

### Test Block Production

```bash
curl -X POST -H "Content-Type: application/json" \
  -d '{"id":1,"jsonrpc":"2.0","method":"eth_blockNumber"}' \
  http://localhost:9666
```

**Expected:** `{"jsonrpc":"2.0","id":1,"result":"0x..."}`

---

## 🎮 Usage

### Your DevNet Configuration

| Parameter | Value | Purpose |
|-----------|-------|---------|
| **Chain ID** | 181222 | Network identifier |
| **RPC URL** | http://127.0.0.1:9666 | JSON-RPC endpoint |
| **WebSocket** | ws://127.0.0.1:9666 | WebSocket endpoint |
| **MSP Backend** | http://127.0.0.1:8080 | Storage API |
| **Currency** | SH (StorageHub) | Native token |
| **Block Time** | 6 seconds | Block interval |

### Common Operations

#### Stop the DevNet

In the terminal where devnet is running:
```
Press Ctrl + C
```

#### Restart the DevNet

```bash
cd ~/storage-hub/test
pnpm docker:start:solochain-evm:initialised
```

#### View Container Logs

```bash
# Backend logs
docker logs storage-hub-sh-backend-1 --tail 50

# Blockchain node logs
docker logs storage-hub-sh-bsp-1 --tail 50
```

#### Check Resource Usage

```bash
docker stats --no-stream
```

---

## 🔧 Troubleshooting

### Port Already in Use

**Error:** `address already in use`

**Solution:**
```bash
# Stop conflicting service (e.g., PostgreSQL)
sudo systemctl stop postgresql

# Retry devnet start
pnpm docker:start:solochain-evm:initialised
```

### Docker Permission Denied

**Error:** `permission denied while trying to connect to Docker daemon`

**Solution:**
```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Apply immediately
newgrp docker
```

### Full troubleshooting guide: [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

---

## 🏗️ What's Running

### Container Details

#### 1. Backup Storage Provider (BSP)
- **Port:** 9666
- **Purpose:** Main blockchain node, backup storage
- **Role:** Stores file backups, produces blocks

#### 2. Main Storage Provider 1 (MSP-1)
- **Port:** 9777
- **Purpose:** Primary storage provider
- **Role:** Handles file storage and retrieval

#### 3. Main Storage Provider 2 (MSP-2)
- **Port:** 9778
- **Purpose:** Secondary storage provider
- **Role:** Redundancy and load balancing

#### 4. User Node
- **Port:** 9888
- **Purpose:** Client interaction node
- **Role:** Handles user requests

#### 5. Fisherman
- **Port:** 9999
- **Purpose:** Network validator
- **Role:** Monitors network integrity

#### 6. Backend API
- **Port:** 8080
- **Purpose:** REST API server
- **Role:** File upload/download interface

#### 7. PostgreSQL Database
- **Port:** 5432
- **Purpose:** Metadata storage
- **Role:** Stores file metadata and indices

---

## 🚀 Next Steps

Once your devnet is running, explore these options:

### 1. Upload Your First File

Follow the [File Upload Guide](docs/FILE_UPLOAD.md) to:
- Install DataHaven SDK
- Create a storage bucket
- Upload and retrieve files

### 2. Deploy Smart Contracts

DataHaven is EVM-compatible! Deploy Solidity contracts:
```bash
# Coming soon: Smart contract deployment guide
```

### 3. Explore the SDK

Learn the StorageHub SDK:
- [Official SDK Documentation](https://docs.datahaven.xyz/)
- [API Reference](https://docs.datahaven.xyz/api/)

### 4. Move to Testnet

Once comfortable with local devnet:
- Deploy to DataHaven Testnet
- Get test tokens
- Join the community

### 5. Build Applications

Start building decentralized apps:
- File sharing dApp
- NFT storage platform
- Decentralized social media

---

## 🎓 Learning Resources

### Official Documentation
- [DataHaven Docs](https://docs.datahaven.xyz/)
- [StorageHub GitHub](https://github.com/Moonsong-Labs/storage-hub)

### Technologies Used
- [Docker Documentation](https://docs.docker.com/)
- [Substrate Framework](https://substrate.io/)
- [Rust Programming](https://www.rust-lang.org/)
- [Node.js Guide](https://nodejs.org/)

### Community
- [DataHaven Discord](#) (Coming soon)
- [DataHaven Twitter](#) (Coming soon)

---

## 🤝 Contributing

Found an issue? Have a suggestion? Contributions are welcome!

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

### Areas for Contribution
- 📝 Documentation improvements
- 🐛 Bug fixes
- 🆕 Additional examples
- 🌍 Translations

---

## 📝 License

This guide is provided as-is for educational purposes.

DataHaven and StorageHub are developed by Moonsong Labs.

---

## 🙏 Acknowledgments

- **Moonsong Labs** - For developing DataHaven
- **Substrate/Polkadot** - For the blockchain framework
- **Docker Community** - For containerization tools
- **Open Source Community** - For making this possible

---

## 📊 Project Stats

- ⭐ **Difficulty:** Intermediate
- ⏱️ **Setup Time:** 1-2 hours
- 💾 **Disk Space:** ~10 GB
- 🎯 **Success Rate:** High (with this guide!)

---

## 💬 Support

Having trouble? Here's how to get help:

1. **Check [Troubleshooting Guide](TROUBLESHOOTING.md)** - Most issues covered
2. **Review [Common Issues](#troubleshooting)** - Quick fixes
3. **Open an Issue** - Report bugs or ask questions
4. **Join Community** - Connect with other users

---

## 🎯 Tested Environment

This guide has been tested on:
- **OS:** Ubuntu 24.04.1 LTS
- **Docker:** 28.2.2
- **Node.js:** v24.12.0
- **Rust:** 1.92.0
- **Hardware:** i7 11th gen, 8GB RAM, 100GB disk

---

## 📅 Updates

**Last Updated:** December 2024
**Version:** 1.0.0
**Status:** ✅ Active and maintained

---

## ⭐ Star This Repository!

If this guide helped you, please star the repository to help others find it!

---

**Ready to get started? Head to [PREREQUISITES.md](PREREQUISITES.md) to begin!** 🚀

---

*Made with ❤️ for the blockchain community*
