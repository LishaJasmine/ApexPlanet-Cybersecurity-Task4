# Task 4 – Security Testing Cheatsheet

## 1. Network Scanning

```bash
ip -br a
ping -c 4 192.168.56.101
nmap -sV 192.168.56.101
```

## 2. Metasploit

```bash
msfconsole
search unreal
show options
sessions -l
sysinfo
getuid
```

## 3. Password Security

```bash
hydra -h
john --help
john --show hashes.txt
```

## 4. Social Engineering Simulation

```bash
python3 -m http.server 8000
```

Open `http://127.0.0.1:8000` in Firefox.

## 5. Malware Analysis

```bash
file benign_sample.sh
cat benign_sample.sh
sha256sum benign_sample.sh
bash -x benign_sample.sh
```

## 6. System Hardening

```bash
sudo apt update
sudo ufw status
sudo ufw enable
sudo systemctl status ssh
```

## Important
Run security-testing commands only in authorised environments. These commands are references; not every command was successfully executed or verified during this task.
