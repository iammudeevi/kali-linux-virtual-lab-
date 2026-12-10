# VIRTUAL LAB SETUP USING KALI LINUX
## Ethical Hacking Internship Project

### 1. Introduction
The purpose of this project is to create a safe and isolated virtual lab environment using Kali Linux and VirtualBox. This lab is used to learn ethical hacking and practice cybersecurity techniques safely.

### 2. System Requirements
- RAM: 8 GB recommended
- Free Disk Space: 30 GB
- Virtualization enabled in BIOS

### 3. VirtualBox Installation
VirtualBox is a free virtualization software used to run operating systems inside a virtual machine.

Official Website:
https://www.virtualbox.org/

### 4. Kali Linux Download
Kali Linux is a Linux distribution designed for cybersecurity and penetration testing.

Official Download:
https://www.kali.org/get-kali/

The official VirtualBox image should be downloaded only from Kali Linux's official website.

### 5. Virtual Machine Configuration
The Kali Linux virtual machine configuration:

- Memory: 2–4 GB RAM
- Processors: 2 CPU cores
- Operating System: Kali Linux
- Virtualization Software: Oracle VirtualBox

Import the downloaded image into VirtualBox and start the virtual machine.

### 6. Login and System Update
After starting Kali Linux:
1. Log in to the system.
2. Change the default password.
3. Open the terminal.
4. Run the following commands:

```bash
sudo apt update
sudo apt full-upgrade -y
```

### 7. Network Configuration

**NAT Networking:**
NAT allows the virtual machine to access the internet through the host computer.

**Host-Only Networking:**
Host-only networking allows communication between the host computer and the virtual machine.

**Bridged Networking:**
Bridged networking connects the virtual machine directly to the physical network.

NAT is used for internet access and system updates in this lab.

### 8. Create a Virtual Machine Snapshot
Create a snapshot named:

`clean install`

This snapshot helps restore the virtual machine to its original state whenever required.

### 9. Importance of an Isolated Practice Lab
A practice lab must be isolated to protect the main computer and personal data. Ethical hacking experiments may involve potentially harmful files or commands. An isolated virtual machine provides a safe environment for learning and testing. It prevents accidental damage to the host operating system and other networks. Therefore, isolation is important for safe and responsible cybersecurity practice.

### 10. Conclusion
This project explains how to set up a Kali Linux virtual lab using VirtualBox. It provides a controlled environment for learning ethical hacking, Linux commands, networking, and cybersecurity concepts safely.

### 11. Official References
- https://www.kali.org/
- https://www.virtualbox.org/

### 12. Project Evidence
Add screenshots below after completing each step:

1. System requirements
2. VirtualBox installation
3. Kali Linux download
4. Virtual machine configuration
5. Kali Linux login and password change
6. System update
7. Network configuration
8. clean install snapshot
