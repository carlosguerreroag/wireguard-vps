# WireGuard VPS — Automated Provisioning & Deployment

<a id="readme-top"></a>

![Ansible](https://img.shields.io/badge/Ansible-2.14+-EE0000?style=flat-square&logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-VPN-88171A?style=flat-square&logo=wireguard&logoColor=white)
![Status](https://img.shields.io/badge/status-production--ready-brightgreen?style=flat-square)

<br />
<div align="center">
  <a href="https://github.com/carlosguerreroag/wireguard-vps">
    <img src="screenshots/banner.png" alt="banner" width="1000" height="800">
  </a>
</div>

**One command. Fresh VPS to fully-hardened WireGuard VPN with your local machine already connected.**
<br />

---

### 🎯 TL;DR

This project automates the **entire lifecycle** of the deployment of a WireGuard VPN server on a fresh cloud VPS (AWS EC2, Hetzner, DigitalOcean, etc.). Run a single `ansible-playbook` command and you get:

- A non-root admin user + a dedicated `deploy` user for CI/CD (Github Actions, Docker contexts, you name it... :))
- SSH key-only authentication, Fail2Ban with permanent bans, UFW deny-all firewall
- Docker Engine installed from the official APT repository
- WireGuard running in a container with a peer config auto-generated
- The peer config **imported into NetworkManager on your local machine** before the playbook even finishes

No manual SSH, no copy-pasted commands, no `apt install` roulette. Idempotent, modular, and cloud-agnostic.

Instead of manually SSH-ing into a fresh server and spending 30 minutes copy-pasting commands — installing Docker, hardening SSH, configuring UFW, setting up Fail2Ban, deploying WireGuard, and importing the peer config — you run **one command** and get a fully locked-down VPN server with your local machine already connected to it.

It's cloud-agnostic (any Debian/Ubuntu-based VPS works), idempotent (safe to re-run), and structured for CI/CD pipelines via the dedicated `deploy` user.

**After your environment setup is done and the main Ansible playbook completed its execution, you will have your VPS fully configured and secured, and also your PC will be connected via WireGuard to the VPS ready to start browsing safely right away!**

---

### 🧠 Key Points

| Area | What it shows |
|---|---|
| **Infrastructure as Code** | Modular Ansible playbooks orchestrated through a single entrypoint with `import_playbook` |
| **Security hardening** | SSH key-only auth, root lockdown, Fail2Ban + UFW, password-locked service accounts |
| **Secret management** | Ansible Vault for sensitive credentials, decrypted at runtime only |
| **Containerization** | Docker Compose stack with Jinja2-templated `.env` files (PUID/PGID/HOSTNAME injected dynamically) |
| **Networking & VPN** | UFW rule design, WireGuard peer provisioning, NetworkManager config import |
| **CI/CD readiness** | Dedicated `deploy` user with ephemeral SSH keypair for GitHub Actions or similar runners |
| **Idempotency** | Safe to re-run; uses `register`/`when` blocks and `changed` detection to avoid drift |
| **Linux sysadmin** | User management, systemd services, package management, timezone/hostname config |

---

### 🛠️ Tooling

| Tool | Role |
|---|---|
| **Ansible** | Infrastructure as Code — automates the entire server lifecycle |
| **Ansible Vault** | Encrypted secret storage (`vault.yaml`) for credentials |
| **Docker / Docker Compose** | Runs WireGuard via [linuxserver/wireguard](https://docs.linuxserver.io/images/docker-wireguard) |
| **UFW + Fail2Ban** | Firewall hardening and brute-force SSH protection |
| **WireGuard** | VPN tunnel — lightweight, kernel-level, blazing fast |
| **Jinja2** | Template engine for dynamic `.env` generation |
| **NetworkManager** | Auto-imports the generated peer config on the control node |
| **EC2 / VPS** | Target cloud instance (cloud-agnostic — any Debian/Ubuntu VPS works) |

---

### 🏗️ Project structure

```
.
├── ansible/
│   ├── files/
│   │   └── etc/
│   │       ├── fail2ban/jail.local    # Fail2Ban SSH jail config
│   │       └── ssh/sshd_config        # Hardened SSH config
│   └── playbooks/
│       ├── init.yaml                  # Main entrypoint — imports all playbooks
│       ├── common/
│       │   ├── settings.yaml          # User provisioning + OS hardening
│       │   └── deployable.yaml        # CI/CD deploy user + key management
│       ├── docker/
│       │   └── docker-engine.yaml     # Docker Engine install
│       └── wireguard/
│           ├── node.yaml              # WireGuard stack deployment
│           └── templates/
│               └── env.j2             # Jinja2 template for .env
└── docker/
    └── docker-compose.yaml            # WireGuard container definition
```

---

### 📋 Prerequisites

- **Control node** (your local machine or CI runner): Linux with `ansible`, `ssh-keygen`, `nmcli` installed
- **Target host**: a fresh Debian/Ubuntu VPS reachable over SSH, with the public key of your control node pre-authorized (cloud providers do this automatically)
- **Vault file** at `/etc/ansible/group_vars/all/vault.yaml` on the control node with this structure:

  ```yaml
  security:
    ec2:
      admin_pw: "<hashed-password>"           # mkpasswd --method=sha-512
      admin_pw_unhashed: "<plaintext-pw>"     # used only for initial bootstrap
  ```

- **Ansible inventory** (`inventory.yaml`):

  ```yaml
  all:
    children:
      ec2-nodes:
        hosts:
          your-vps.example.com:
            ansible_host: <PUBLIC_IP>
  ```

---

### 🚀 Quick start

```bash
# 1. Clone
git clone https://github.com/carlosguerreroag/wireguard-vps.git
cd wireguard-vps

# 2. Make sure your vault is in place
ansible-vault view /etc/ansible/group_vars/all/vault.yaml

# 3. Launch the whole stack
ansible-playbook ansible/playbooks/init.yaml -i inventory.yaml
```

That's it. The four playbooks run in order — you don't need to call them individually.

---

### 🔁 Execution flow

```
            ┌──────────────────────────────────┐
            │       init.yaml (entrypoint)     │
            └──────────────┬───────────────────┘
                           │ import_playbook
       ┌───────────────────┼──────────────────────────┐
       ▼                   ▼                          ▼
┌─────────────┐   ┌──────────────────┐   ┌─────────────────────┐
│ settings    │   │ deployable       │   │ docker-engine       │
│ ─ ─ ─ ─ ─  │   │ ─ ─ ─ ─ ─ ─ ─ ─  │   │ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │
│ • Admin     │   │ • deploy user    │   │ • Docker APT repo   │
│   user      │   │ • SSH keypair    │   │ • deploy → docker   │
│ • SSH       │   │   (backed up +   │   │   group             │
│   hardening │   │   deleted)       │   │ • docker-compose    │
│ • UFW +     │   │ • GitHub Actions │   │   plugin            │
│   Fail2Ban  │   │   ready          │   │                     │
└─────────────┘   └──────────────────┘   └──────────┬──────────┘
                                                    │
                                                    ▼
                                       ┌─────────────────────────┐
                                       │ wireguard/node          │
                                       │ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ │
                                       │ • UFW: 51820/udp +      │
                                       │   51821/tcp             │
                                       │ • Compose stack deploy  │
                                       │ • Jinja2 .env template  │
                                       │ • Auto-import peer on   │
                                       │   local NetworkManager  │
                                       └─────────────────────────┘
```

---

### 🧩 What each playbook does

#### 1. `common/settings.yaml` — Initial provisioning & OS hardening
- Detects the first working SSH user and bootstraps an **admin user** (`carlos`) with SSH key auth
- Removes default cloud users (e.g. `ubuntu`) for security
- Applies a hardened `sshd_config` (no root login, key-only auth, rate limiting)
- Sets up **Fail2Ban** with a permanent ban via UFW after 7 failed SSH attempts
- Configures the firewall (**UFW**) with deny-all-default + SSH allow rule
- Locks the `root` account password
- Sets timezone, hostname, and runs a full system upgrade with auto-reboot

#### 2. `common/deployable.yaml` — CI/CD-ready deploy user
- Creates a `deploy` user with no password (key-only access)
- Generates an SSH keypair on the server, **backs it up locally**, then deletes it from the server
- Adds both the local admin key and the generated key as authorized keys — ready for **GitHub Actions SSH deployments**

#### 3. `docker/docker-engine.yaml` — Docker Engine installation
- Installs Docker from the official APT repository (not the Ubuntu snap)
- Adds the `deploy` user to the `docker` group
- Installs `docker-compose-plugin` for `docker compose` support

#### 4. `wireguard/node.yaml` — WireGuard VPN deployment
- Opens UDP port `51820` and the management TCP port `51821` on UFW
- Copies the Docker Compose stack + generates a dynamic `.env` file via **Jinja2** template (PUID, PGID, hostname)
- Deploys the WireGuard container with auto-recreate on config changes
- Imports the generated peer configuration **directly into NetworkManager on your local machine** — you're connected to the VPN before the playbook even finishes

---

### 🔐 Security-first design

The playbooks don't just install software — they lock the server down to production standards before anything else goes live. UFW is configured with a **deny-all-default** policy: only SSH (TCP 22), WireGuard (UDP 51820), and the management interface (TCP 51821) are allowed in. Everything else is dropped.

On top of the firewall, **Fail2Ban** monitors SSH logs and enforces a permanent UFW ban after 7 failed authentication attempts within a 5-minute window — once you're banned, you stay banned. The SSH daemon itself is hardened via a custom `sshd_config`: root login and password authentication are disabled, only the explicitly whitelisted users (`carlos` and `deploy`) can connect, key-based auth is mandatory, and connection limits are capped at 3 attempts and 2 concurrent sessions with a 30-second grace period.

Both service accounts are password-locked — authentication is exclusively via SSH keys. The `deploy` user doesn't even have a keypair on disk after provisioning: it's generated, backed up to the control node, and deleted from the server, leaving behind only the authorized public keys needed for CI/CD pipelines.

---

# Contact

* [LinkedIn Profile](https://linkedin.com/in/carlosguerreroaguilera/)
* [Github Profile](https://github.com/carlosguerreroag/)

---

# Acknowledgments

These are a list of links of resources I found helpful while doing this project and would like to give credit to!

* [Christian Lempa - YouTube](https://www.youtube.com/@christianlempa)
* [Dreams of Code - YouTube](https://www.youtube.com/@dreamsofcode)
* [DaveOps - YouTube](https://www.youtube.com/@daveops)

---

<p align="center">
  <sub>Built with ☕ and way too many SSH sessions — by a Linux enthusiast who's got a bit tired of manual provisioning.</sub>
</p>

<p align="right">(<a href="#readme-top">back to top</a>)</p>
