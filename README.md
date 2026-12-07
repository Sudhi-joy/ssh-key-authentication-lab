# SSH Public Key Authentication Lab

## Overview

A hands-on IT infrastructure and cybersecurity lab focused on configuring SSH public key authentication between Windows 11 and an Ubuntu virtual machine hosted on Microsoft Hyper-V.

The project demonstrates SSH key generation, remote access, Linux file permissions, authentication verification and troubleshooting.

## Objectives

- Generate an Ed25519 SSH key pair.
- Configure SSH public key authentication.
- Understand public and private key management.
- Configure Linux file permissions.
- Establish remote access using SSH keys.
- Investigate SSH authentication using verbose logs.

## Environment

| Component | Technology |
|---|---|
| Host OS | Windows 11 |
| Guest OS | Ubuntu 22.04 LTS |
| Hypervisor | Microsoft Hyper-V |
| SSH Client | OpenSSH |
| Command-Line Interface | Windows PowerShell / Bash |
| Key Algorithm | Ed25519 |
| Text Editor | Nano |
| Protocol | SSH (TCP Port 22) |

## 1. Ubuntu Environment Verification

Verified the username and IP address of the Ubuntu virtual machine.

```bash
whoami
hostname -I
```

Lab environment:

- Username: sudhi
- IP address: 172.17.90.120

## 2. SSH Key Pair Generation

Generated an Ed25519 SSH key pair using Windows PowerShell.

```powershell
ssh-keygen -t ed25519
```

The following files were created:

```text
C:\Users\User\.ssh\
├── id_ed25519
└── id_ed25519.pub
```

| File | Purpose |
|---|---|
| id_ed25519 | Private key |
| id_ed25519.pub | Public key |

A passphrase was configured to protect the private key.

![SSH Key Generation](screenshots/ssh-key-generation.png)

## 3. Public Key Retrieval

Displayed the public key using PowerShell.

```powershell
Get-Content $env:USERPROFILE\.ssh\id_ed25519.pub
```

The public key was copied for registration on the Ubuntu virtual machine.

The private key remained on the Windows computer.

## 4. Initial SSH Connection

Connected to Ubuntu using the existing password authentication method.

```powershell
ssh sudhi@172.17.90.120
```

## 5. Public Key Registration

Created the SSH configuration directory on Ubuntu.

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
```

Opened the authorized_keys file.

```bash
nano ~/.ssh/authorized_keys
```

![Authorized Keys Editor](screenshots/authorized-keys-editor.png)

Copied the Windows public key into the authorized_keys file and saved the configuration.

## 6. Linux File Permissions

Configured appropriate permissions for the SSH directory and authorized_keys file.

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

| File or Directory | Permission | Purpose |
|---|---|---|
| ~/.ssh | 700 | Full access for the owner only |
| authorized_keys | 600 | Read and write access for the owner only |

![SSH Permissions Setup](screenshots/ssh-permissions-setup.png)

## 7. SSH Public Key Authentication

Disconnected from Ubuntu.

```bash
exit
```

Reconnected from Windows PowerShell.

```powershell
ssh sudhi@172.17.90.120
```

Instead of requesting the Ubuntu account password, SSH requested the private key passphrase.

```text
Enter passphrase for key 'C:\Users\User\.ssh\id_ed25519':
```

Successfully logged in and verified the remote username.

```bash
whoami
```

![SSH Key Login Success](screenshots/ssh-key-login-success.png)

## 8. SSH Debugging and Authentication Verification

Executed SSH in verbose mode to investigate the connection and authentication process.

```powershell
ssh -v sudhi@172.17.90.120
```

Examined the following information:

- SSH client and server versions.
- TCP connection establishment.
- Available SSH identity files.
- Key exchange algorithms.
- Public key authentication.

![SSH Debug Output](screenshots/ssh-debug-output.png)

The original lab notes also recorded the following authentication messages:

```text
Offering public key
Server accepts key
```

These messages indicated that the SSH server accepted the registered public key. Successful remote login was verified separately.

## 9. Troubleshooting

### Issue 1: Passphrase Confirmation Mismatch

**Problem:**

The passphrase confirmation did not match during SSH key generation.

**Resolution:**

Re-entered and confirmed the passphrase correctly.

**Result:**

Successfully generated the Ed25519 key pair.

### Issue 2: Public Key Registration

**Problem:**

The correct location and procedure for registering the public key on Ubuntu were initially unclear.

**Resolution:**

Registered the public key in the following file:

```text
~/.ssh/authorized_keys
```

Configured the required file and directory permissions.

**Result:**

Successfully established SSH public key authentication.

## 10. Authentication Architecture

```mermaid
flowchart LR
    A[Windows 11] --> B[OpenSSH Client]
    B --> C[Local Private Key]
    C --> D[SSH Authentication]
    E[Ubuntu VM] --> F[Authorized Public Key]
    F --> D
    D --> G[Authenticated SSH Session]
```

## 11. Security Concepts Demonstrated

| Security Concept | Implementation |
|---|---|
| Authentication | SSH public key authentication |
| Asymmetric Cryptography | Ed25519 key pair |
| Access Control | Linux file permissions |
| Key Management | Separation of public and private keys |
| Private Key Protection | Passphrase |
| Secure Remote Access | Encrypted SSH connection |
| Troubleshooting | SSH verbose logs |

## Results

- Successfully generated an Ed25519 SSH key pair.
- Registered the public key on Ubuntu.
- Configured appropriate Linux file permissions.
- Successfully established SSH public key authentication.
- Verified remote access from Windows PowerShell.
- Investigated SSH connection and authentication logs.
- Demonstrated the difference between account passwords and private key passphrases.

## Skills Demonstrated

- Windows and Linux administration
- Windows PowerShell
- Linux command-line operations
- Hyper-V virtualisation
- OpenSSH
- SSH public key authentication
- Ed25519 key management
- Linux file permissions
- Access control
- Remote system administration
- Authentication troubleshooting
- Technical documentation

## Related Project

[Hyper-V Ubuntu Remote Access Lab](https://github.com/Sudhi-joy/hyper-v-ubuntu-remote-access)

## Project Information

- Project type: Personal hands-on IT and cybersecurity lab
- Completed: August 7, 2026
- Lab duration: 1 hour
