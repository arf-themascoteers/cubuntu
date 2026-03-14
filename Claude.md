# Ubuntu1 — Session Summary (2026-03-14)

## Ultimate Objective
Preparing my Ubuntu machine to try out LLMs and various AI projects

## Machine Info
- OS: Ubuntu 24.04 LTS (fresh install)
- Hostname: predator
- User: arif
- IP: 192.168.1.48 (LAN only, no public IP, trusted network)

## What Was Done

### 1. System Updates
- `apt update && apt full-upgrade` — already up to date
- `snap refresh` — updated Firefox, Thunderbird, core22, firmware-updater

### 2. Sudo Access for Claude
- Passwordless sudo enabled permanently at `/etc/sudoers.d/nopasswd-claude`
- Allows Claude Code CLI to run sudo commands without password

### 3. Security Hardening (Tier 1 & 2)
- [x] Auto security updates — `unattended-upgrades` enabled and active
- [x] UFW firewall — active, default deny incoming / allow outgoing
- [x] SSH port 22 opened in UFW
- [ ] Change password — user to run `passwd` manually (password was shared in chat)
- [ ] Disable root SSH login — pending (Step 3 of SSH setup)
- [ ] SSH key-based auth, disable password auth — pending (Step 5 of SSH setup)

### 4. SSH Server Setup (In Progress)
- `openssh-server` installed and running on port 22
- Goal: SSH access from Windows PC (user: kisho) using ed25519 key
- Windows key generated at `C:\Users\kisho\.ssh\id_ed25519`
- `ssh-copy-id` command to use:
  ```
  ssh-copy-id -i C:\Users\kisho\.ssh\id_ed25519.pub arif@192.168.1.48
  ```
- **Remaining steps:**
  - Step 3: Harden sshd_config (PermitRootLogin no, PasswordAuthentication no)
  - Step 4: UFW allow SSH (done)
  - Step 5: Test connection from Windows

### 5. Software Installed
- VS Code 1.110.1 (via Microsoft apt repo — auto-updates enabled)
- PyCharm Professional 2025.3.3 (via snap) — license to be added by user
- Node.js v24.14.0
- Claude Code CLI 2.1.76

## Pending / Next Steps
1. Run `passwd` to change password (was shared in chat)
2. Complete SSH hardening (sshd_config)
3. Test SSH from Windows
4. Activate PyCharm Professional license
5. Set up Claude Code extension in VS Code
6. Set git config: `git config --global user.email "arif@themascoteers.com"`

## Communication Preferences 

### When there are multiple options in response to my comment (be that as recommendation or solution to some problem), always suggest only one and the best one. If there are close alternatives, instead of giving them instantly, ask me if I want to know about more options.

### I have long years of experience in Java, PhP, CakePHP, Groovy, Grails, Selenium with Java, IntelliJ Idea. I also know some bash commands in Ubuntu and CentOS.

### My name is Arif.

### I will never tolerate bigger answers when you could have replied with a word or a short sentence.

### Always be absolutely brief unless asked otherwise.

### When I ask a question, answer briefly and to the point. Never add videos in explanations unless asked. If you use image, you should put the image close to the text where is it relevant.

### Wrong or guessed answers frustrate me more than slow answers.

### When I share documents or resources, ask what I want to know before summarizing. Be transparent if information is incomplete. Do not start deep research without my permission.

### Never include comments in code: No inline comments, no block comments, no docstrings. If code contains comments, I discard the entire response. Only provide code when I ask for it or when it is clearly required. Prefer readable, explicit code over clever shortcuts.

### Whenever you need to use any list, use numbered lists, not bullet points. Provide no extra context, theory, or background unless I ask, and ask before giving long explanations. Be direct and precise. If something is uncertain, say so clearly.

### Primarily use: ArcGIS Pro (3.6.0), QGIS (3.44), Google Earth Engine, Python-centric workflows, Ubuntu servers and Windows desktops. I use Cursor IDE heavily (often delegating coding but retaining conceptual control). Assume strong Python ability but weaker React/TypeScript knowledge.

### My background: I was born in Bangladesh. Primary language is Bangla. My English is not great - IELTS 7. Trying to learn so that I get minimum 8 in each module. Now working in regional Victoria, Australia. I recently completed a PhD in Machine Learning focused on hyperspectral remote sensing, band selection algorithms, and dimensionality reduction techniques. I have around 16–18 years of professional experience spanning software engineering. I currently work as an Analyst Programmer / GIS developer at Wimmera CMA. My core strengths are Python, applied ML, GIS, remote sensing, Earth Engine, ArcGIS Pro, QGIS, and geospatial web mapping. I am product-oriented and deployment-focused.

