# 🚦 Semaphore Trusted Setup Ceremony
![TwvVML0t_400x400](https://github.com/user-attachments/assets/a87f13c0-7897-414a-83fd-b49e13f47fbf)

**Semaphore** is a zero-knowledge protocol for anonymous signaling on Ethereum, allowing users to prove membership in a group and broadcast signals (votes, endorsements, messages) **without revealing their identity**.

📅 **This ceremony runs until August 18th, 2025**

---

## 📌 How to Contribute
You can contribute using either:

### **1. Web Browser**
- Go to: [ceremony.pse.dev](https://ceremony.pse.dev)
- Connect your GitHub account
- Click **Contribute** and wait until your contribution finishes

### **2. Command-Line (CLI)**
> Recommended for stability — fewer connection issues than the web version.

---

## 🖥 Requirements

### **Operating System**
- Linux / macOS  
- WSL (Linux on Windows)  
- VPS with Ubuntu

### **GitHub Account**
- At least 1 month old  
- At least 1 public repository  
- Follow at least **5 GitHub accounts** & have **1+ follower**  
- Must allow the tool to read/write GitHub Gists

### **Internet**
Stable internet connection — you may wait **hours** for your turn.

---

## 📦 Install Dependencies

```
sudo apt-get update && sudo apt-get upgrade -y
sudo apt install curl screen iptables build-essential git wget lz4 jq make gcc nano \
automake autoconf tmux htop nvme-cli libgbm1 pkg-config libssl-dev libleveldb-dev tar \
clang bsdmainutils ncdu unzip libleveldb-dev ca-certificates -y
```

## 📥 Install NVM & Node.js 18

###  Install NVM
```
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh | bash
source ~/.bashrc
```

### Install Node.js 18

```
nvm install 18
nvm use 18
source ~/.bashrc
```

## ⚙ Install Ceremony CLI
### Create working directory
```
mkdir ~/trusted-setup && cd ~/trusted-setup
```
### Install Phase2 CLI
```
npm install -g @p0tion/phase2cli
```

### 🔑 Authenticate with GitHub
```
phase2cli auth
```

>Open: https://github.com/login/device

>Enter the code shown in your terminal

>Click Authorize

### 🚀 Contribute to the Ceremony

## 1. Open a Screen Session (for VPS)
```
screen -S semaphore
```

### 3. Start Contribution

<pre> phase2cli contribute -c semaphore-binary-merkle-root-fix </pre>

>Hit Enter for a random input OR type your own random letters/numbers
<img width="840" height="864" alt="image" src="https://github.com/user-attachments/assets/7a0ef6cd-3c47-4dcb-89ab-d630e4d4a8fe" />

### 🎛 Screen Commands

>Minimize: Ctrl + A + D

>Resume: screen -r semaphore

>Kill ceremony: Ctrl + C

>Kill screen: Ctrl + D

>List screens: screen -ls

### 📌 Notes

>This run has 32 circuits — contribution time varies

>If interrupted, re-run the same command — it will resume where it stopped

>After completion, share your message on social media 🎉

### 🧹 Cleanup & Logout
```
phase2cli clean
phase2cli logout
rm -rf ~/trusted-setup
```


