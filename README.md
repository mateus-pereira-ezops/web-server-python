### web-server-python

Simple HTTP web server written in Python for DevOps training.

## Context

This project is part of my Junior DevOps Engineer training – Week 1 (Core Fundamentals).

The objective of this challenge is to:

- Work 100% via terminal (no GUI tools)

- Understand networking fundamentals

- Deploy a simple HTTP service

- Configure firewall rules

- Deploy the application on AWS EC2

- Understand OSI layers, ports, DNS, HTTPS, and TLS

## Week 1 – Essential Foundations

Topics Covered

- Linux process management

- File permissions

- Logs

- Git branching / rebase / merge conflicts

- Networking fundamentals

- Firewall configuration (iptables / ufw)

- Cloud deployment (AWS EC2)

## Project Overview

This repository contains:

- A minimal HTTP server written in Python

- A simple static HTML page

- Manual firewall configuration

- EC2 deployment steps

The server listens on:

http://localhost:8000

## Architecture

Client → Internet → EC2 (AWS) → Port 8000 → Python HTTP Server

Layers involved:

- Layer	Responsibility
- Application	Python HTTP Server
- Transport	TCP (Port 8000)
- Network	IP routing
- Security	Firewall rules (iptables/ufw)
- Cloud	AWS EC2 + Security Groups
- Running Locally
- Create virtual environment using uv
- uv venv
- source .venv/bin/activate
- Run the server
- python main.py or uv run main.py

Server will start on:

http://localhost:8000

## Firewall Configuration (Linux)

Example using UFW (Personally I prefer UFW because it's simpler to configure):

```bash
sudo ufw allow 8000/tcp
sudo ufw enable
sudo ufw status
```

Example using iptables:

```bash
sudo iptables -A INPUT -p tcp --dport 8000 -j ACCEPT
sudo iptables -L
```

## Deploying to AWS EC2

Steps

1. Launch EC2 instance (Amazon Linux or Ubuntu)

2. Configure Security Group:

- Allow inbound TCP port 8000

- Allow SSH (port 22)

3. SSH into instance:

- ssh -i key.pem ec2-user@your-ec2-public-ip

4. Install Python through UV (uv install python)

5. Clone repository

6. Run server (uv run main.py)

## Networking Concepts Learned

### Ports

- 22 → SSH

- 80 → HTTP

- 443 → HTTPS

- 8000 → Custom application port (I'm using UV to run the python web server)

### DNS

Domain names resolve to IP addresses via DNS.

- HTTPS & TLS

- HTTP = unencrypted

- HTTPS = HTTP over TLS

- TLS encrypts communication between client and server

## Next Improvements

- Add HTTPS using Nginx + Let's Encrypt

- Run inside Docker

- Configure systemd service

- Use reverse proxy

- Add logging

- Add CI pipeline

## Learning Outcome

This project reinforces:

- Linux fundamentals

- Networking fundamentals

- Cloud basics

- Security principles

- DevOps mindset: build, deploy, secure
