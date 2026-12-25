# SSH — Windows and Linux Reference Handbook

**OpenSSH from beginner to advanced: connecting to remote servers, managing keys, creating shortcuts, transferring files and troubleshooting.**

Examples use your Windows 11 laptop as the client and a Linux home server as the remote machine. The same concepts apply to Ubuntu, Debian, RHEL, AlmaLinux, Rocky Linux and Fedora. A separate section covers Windows as an SSH server.

All IP addresses, usernames, key names and paths in this handbook are examples. Replace them with your actual configuration. Make changes to servers you own or administer with permission.

## 1. Quick reference

| Goal | Command |
|---|---|
| Connect with default authentication | ssh charles@192.168.1.100 |
| Select a particular private key | ssh -i ~/.ssh/home_key charles@192.168.1.100 |
| Connect on another port | ssh -p 2222 charles@192.168.1.100 |
| Connect with a saved alias | ssh home-server |
| See the effective configuration | ssh -G home-server |
| Diagnose a connection | ssh -vvv home-server |
| Generate a key | ssh-keygen -t ed25519 -C "home-server" |
| Load an agent key | ssh-add ~/.ssh/home_key |
| List agent keys | ssh-add -l |
| Upload a file | scp notes.md home-server:~/ |
| Download a file | scp home-server:~/notes.md . |
| Interactive file transfer | sftp home-server |
| End a session | exit |

Commands involving SSH itself normally work in both PowerShell and Bash when OpenSSH is installed. Operating system commands for services, permissions and installing packages differ.

## 2. How SSH works

SSH means Secure Shell. It encrypts the connection between a client and a server and authenticates the parties.

~~~text
Windows laptop / Linux client
        |
        | SSH connection, usually TCP 22
        v
Remote server (sshd)
        |
        v
Authenticated remote user session
~~~

| Component | Meaning |
|---|---|
| ssh | Client program used to connect. |
| sshd | Server program listening for SSH connections. |
| ssh-keygen | Creates and manages key pairs and fingerprints. |
| ssh-agent | Holds or manages unlocked authentication identities for the client. |
| ssh-add | Adds/removes keys from the agent. |
| scp | Copies files using SSH-based transport. |
| sftp | Interactive secure file transfer using SSH. |
| ssh-keyscan | Collects advertised server host keys; does not establish their authenticity. |

The client and the server can use different operating systems. You do not need an SSH server running on your Windows laptop just to connect to Linux.

The server must be reachable over the network. Its firewall and any router/VPN/cloud rules must permit your connection. Prefer a private management network or VPN rather than publishing SSH broadly.

## 3. Install OpenSSH

### Windows PowerShell

First check whether the client is available:

~~~powershell
Get-Command ssh
ssh -V
~~~

If it is missing, open PowerShell as Administrator and inspect optional capabilities:

~~~powershell
Get-WindowsCapability -Online -Name OpenSSH*
Add-WindowsCapability -Online -Name OpenSSH.Client~~~~0.0.1.0
~~~

The second command installs the client. You only need OpenSSH Server if you want other computers to connect to Windows itself.

### Ubuntu / Debian

~~~bash
sudo apt update
sudo apt install openssh-client
~~~

To make this machine accept incoming SSH connections:

~~~bash
sudo apt install openssh-server
sudo systemctl enable --now ssh
systemctl status ssh
~~~

### RHEL / AlmaLinux / Rocky Linux / Fedora

~~~bash
sudo dnf install openssh-clients
~~~

For the SSH server:

~~~bash
sudo dnf install openssh-server
sudo systemctl enable --now sshd
systemctl status sshd
~~~

These are common systemd service names. Some installations use socket activation or a different unit. Check the actual installed service before changing it.

## 4. Understand Linux and Windows paths

| Purpose | Windows PowerShell | Linux Bash |
|---|---|---|
| Home directory | $HOME or $env:USERPROFILE | $HOME or ~ |
| SSH directory | $HOME\.ssh | ~/.ssh |
| Client config | $HOME\.ssh\config | ~/.ssh/config |
| Private key | $HOME\.ssh\id_ed25519 | ~/.ssh/id_ed25519 |
| Public key | $HOME\.ssh\id_ed25519.pub | ~/.ssh/id_ed25519.pub |
| Host fingerprints | $HOME\.ssh\known_hosts | ~/.ssh/known_hosts |
| System-wide client config (if present) | C:\ProgramData\ssh\ssh_config | /etc/ssh/ssh_config |
| Server configuration | C:\ProgramData\ssh\sshd_config | /etc/ssh/sshd_config |
| User public key authorization on server | User's .ssh\authorized_keys (administrator exception below) | ~/.ssh/authorized_keys |

In PowerShell, the filesystem provider supports ~ in paths. For external programs, an explicit $HOME path is often simplest. OpenSSH also understands ~ in identity file paths and configuration on supported Windows versions.

Windows:

~~~powershell
Set-Location $HOME
Get-ChildItem -Force $HOME\.ssh
~~~

Linux:

~~~bash
cd ~
ls -la ~/.ssh
~~~

If the SSH directory does not yet exist:

~~~powershell
New-Item -ItemType Directory -Force -Path "$HOME\.ssh"
~~~

~~~bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
~~~

Do not create or edit a key file in a public directory. Keep private keys protected from other accounts. On Windows, NTFS access control lists (ACLs) serve a similar purpose to Unix ownership and chmod permissions.

### What does ~/.ssh/* mean?

The asterisk is a wildcard matching multiple filesystem entries.

~~~powershell
Get-ChildItem ~/.ssh/*
Get-ChildItem ~/.ssh/*.pub
~~~

~~~bash
ls ~/.ssh/*
ls ~/.ssh/*.pub
~~~

Do NOT use a wildcard as the identity file argument:

~~~text
ssh -i ~/.ssh/* charles@192.168.1.100
~~~

SSH expects a particular identity file after -i. Shell wildcard behavior also differs across Bash and PowerShell. Instead, name the actual key.

## 5. Connecting with SSH

General syntax:

~~~text
ssh username@hostname
ssh -i keyfile -p port username@hostname
~~~

Examples:

~~~bash
ssh charles@192.168.1.100
ssh charles@server.example.test
ssh -p 2222 charles@192.168.1.100
~~~

A hostname must resolve to an address reachable from the client. A custom local SSH alias does not require a DNS record if its HostName specifies the IP.

| Option | Meaning |
|---|---|
| -i | Choose an identity file, usually the private key. |
| -p | Remote SSH port (default 22). |
| -l | Remote username, alternative to username@host. |
| -v, -vv, -vvv | Increasing diagnostic verbosity. |
| -V | Show SSH version and exit. |
| -G | Print resolved client configuration and exit. |
| -F | Specify another SSH client configuration file. |
| -o | Set a client configuration option for this invocation. |
| -4 / -6 | Require IPv4 or IPv6 respectively. |
| -t | Request an interactive pseudo-terminal. |
| -T | Disable pseudo-terminal allocation. |
| -N | Do not run a remote command; useful for port forwarding. |
| -L | Local port forwarding. |
| -R | Remote port forwarding; restrict and authorize carefully. |
| -D | Dynamic SOCKS forwarding; only for authorized use. |
| -J | Connect through a jump host. |
| -A | Forward the authentication agent; avoid unless specifically needed and trusted. |

Example executing a single Linux command remotely:

~~~bash
ssh home-server "hostname; uptime"
~~~

These commands execute using the remote user's permissions. You are not automatically root.

## 6. Create your SSH key pair

On either platform:

~~~bash
ssh-keygen -t ed25519 -C "charles-home-server"
~~~

| Option | Meaning |
|---|---|
| -t ed25519 | Selects the key algorithm. |
| -C | Adds a comment for identifying the key. |
| -f | Specify the output private key path. |
| -b | Bit length for algorithms such as RSA. Not needed for Ed25519. |
| -p | Change the passphrase on an existing private key. |
| -l | Display a key fingerprint. |
| -y | Derive the public key from a private key. |

When prompted for a location, use the default or pick a distinct private key name. Do not overwrite an existing key unless you deliberately intend to replace it. Choose a strong passphrase and save a protected backup.

Custom key from Windows:

~~~powershell
ssh-keygen -t ed25519 -C "home-server" -f "$HOME\.ssh\home_key"
~~~

Custom key from Linux:

~~~bash
ssh-keygen -t ed25519 -C "home-server" -f ~/.ssh/home_key
~~~

This produces home_key (private) and home_key.pub (public).

A supported alternative for environments that require RSA, such as some FIPS-policy systems:

~~~bash
ssh-keygen -t rsa -b 3072 -C "home-server"
~~~

Follow your deployment's crypto policy. Do not choose deprecated key algorithms to solve compatibility errors.

### Key file purposes

| File | What to do with it |
|---|---|
| home_key | Keep private on the client; do not copy to remote servers or Git. |
| home_key.pub | Share with the intended server administrator and authorize on the server. |
| authorized_keys | Server-side list of client public keys permitted to authenticate as that account. |
| known_hosts | Client-side record of server identities, not client authorization. |

Public-key login proves possession of the private key by signing authentication data. The private key itself does not need to be transmitted to the server.

## 7. Authorize your public key on a Linux server

First use a trusted existing login or the physical/VM console. Keep access available until key login is verified.

### From Linux with ssh-copy-id

~~~bash
ssh-copy-id -i ~/.ssh/home_key.pub charles@192.168.1.100
~~~

Custom remote port:

~~~bash
ssh-copy-id -i ~/.ssh/home_key.pub -p 2222 charles@192.168.1.100
~~~

Note: ssh-copy-id -i points to the PUBLIC key; ssh -i usually points to the PRIVATE key.

### From Windows PowerShell

Display only the public key:

~~~powershell
Get-Content "$HOME\.ssh\home_key.pub"
~~~

On the Linux server, using the intended user account:

~~~bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
~~~

Paste the entire public key on its own line. Preserve existing authorized keys. Save the file. Do not paste the private key.

Inspect ownership:

~~~bash
ls -ld ~/.ssh
ls -l ~/.ssh/authorized_keys
~~~

The SSH directory and authorization file should have safe ownership and not be writable by unrelated users. If you are fixing files for another account, target that specific account, not the administrator's home. On SELinux systems, check labels and use restorecon for the account's .ssh directory when appropriate.

### Test from Windows

~~~powershell
ssh -i "$HOME\.ssh\home_key" -o IdentitiesOnly=yes -o PreferredAuthentications=publickey -o PasswordAuthentication=no charles@192.168.1.100
~~~

Run the equivalent with ~/.ssh/home_key on Linux. Verify your remote identity and administrative privileges:

~~~bash
whoami
hostname
sudo -l
~~~

A key passphrase prompt is not the same as the remote account password. If you have set a passphrase, the client may prompt you to unlock the private key.

## 8. Stop typing -i, username and hostname

SSH automatically checks standard identity filenames such as ~/.ssh/id_ed25519 and ~/.ssh/id_rsa, as well as applicable agent keys and configured identities. A custom filename will not necessarily be discovered automatically.

The best shortcut is the per-user SSH config file.

### Windows

Create the directory if necessary, then open Notepad:

~~~powershell
New-Item -ItemType Directory -Force -Path "$HOME\.ssh"
notepad "$HOME\.ssh\config"
~~~

Save as config (without .txt). Check with Get-ChildItem -Force $HOME\.ssh. Restrict access to your user and appropriate system/administrative principals.

### Linux

~~~bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/config
chmod 600 ~/.ssh/config
~~~

### Shared config example

~~~sshconfig
Host home-server
    HostName 192.168.1.100
    User charles
    Port 22
    IdentityFile ~/.ssh/home_key
    IdentitiesOnly yes

Host control-plane
    HostName 192.168.1.110
    User charles
    IdentityFile ~/.ssh/k8s_key
    Port 22
    IdentitiesOnly yes

Host worker-1
    HostName 192.168.1.111
    User charles
    IdentityFile ~/.ssh/k8s_key
    IdentitiesOnly yes

Host worker-2
    HostName 192.168.1.112
    User charles
    IdentityFile ~/.ssh/k8s_key
    IdentitiesOnly yes

Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
    ConnectTimeout 10
~~~

The aliases are custom names. Make sure the named keys actually exist and are authorized on the corresponding servers.

Now connect with:

~~~bash
ssh home-server
ssh control-plane
ssh worker-1
ssh worker-2
~~~

### Line-by-line meaning

| Directive | Meaning |
|---|---|
| Host | Pattern/alias that selects a configuration section. |
| HostName | Actual DNS name or IP address used for connection. |
| User | Account name on the remote server. |
| Port | Remote SSH listening port. |
| IdentityFile | Specific identity path. Multiple directives may add multiple identities. |
| IdentitiesOnly yes | Restrict offered authentication identities to the explicitly/default configured identities rather than every extra identity available from the agent. |
| ServerAliveInterval 60 | Send an encrypted keepalive request after 60 seconds without receiving data. |
| ServerAliveCountMax 3 | Disconnect after the configured number of unanswered keepalives. |
| ConnectTimeout 10 | Limit initial connection and handshake time. |
| Host * | Apply default settings to all matching SSH hosts. |
| ProxyJump | Use a named jump host to access a remote machine. |
| ForwardAgent no | Do not expose the local agent through the SSH connection. |
| BatchMode yes | Avoid interactive prompts for automation; only use with already working trusted key and host verification. |
| StrictHostKeyChecking yes | Require an existing trusted host key; useful for pre-enrolled automation. |

For most directives, the first matching value wins. Put specific Host sections before the general Host * section. IdentityFile is a notable exception because repeated entries accumulate rather than simply replacing each other. Avoid putting a universal private-key path under Host * unless that is truly intended.

Verify the resolved config before connecting:

~~~bash
ssh -G home-server
~~~

In PowerShell filter the result:

~~~powershell
ssh -G home-server | Select-String "^(hostname|user|port|identityfile|identitiesonly) "
~~~

On Linux:

~~~bash
ssh -G home-server | grep -E '^(hostname|user|port|identityfile|identitiesonly) '
~~~

## 9. SSH Agent — avoid repeated key passphrases

The SSH agent supplies authentication operations on behalf of your client. It does not replace SSH configuration, and you do not need to load a key if you prefer to unlock the file on demand.

### Windows 11

Open PowerShell as Administrator to configure the service:

~~~powershell
Get-Service ssh-agent
Set-Service -Name ssh-agent -StartupType Automatic
Start-Service ssh-agent
~~~

From your ordinary PowerShell session under the actual client user:

~~~powershell
ssh-add "$HOME\.ssh\home_key"
ssh-add -l
ssh home-server
~~~

Windows OpenSSH manages agent keys in the Windows user security context; behavior across restarts can differ from a temporary Linux shell agent. Treat access to your logged-in account as sensitive. Keep a protected backup of the private key.

### Linux

If your desktop or session does not already run a suitable agent:

~~~bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/home_key
ssh-add -l
ssh home-server
~~~

The eval command sets the current shell's agent environment variables from the new agent process. A new shell may need to inherit those variables or use your desktop/system-provided agent.

Common commands:

| Command | Meaning |
|---|---|
| ssh-add keyfile | Load an identity into the agent. |
| ssh-add -l | List fingerprints of loaded identities. |
| ssh-add -L | List public key material of loaded identities. |
| ssh-add -d keyfile | Remove an identity from the agent. |
| ssh-add -D | Remove all loaded identities; does not delete key files. |
| ssh-add -t 1h keyfile | Ask for a one-hour key lifetime where supported by the agent. |

The uppercase and lowercase options are different. Do not add private keys or agent socket details to public logs, and keep agent forwarding disabled unless required.

## 10. Server authentication and host verification

The first time you connect, SSH normally asks whether you trust the server host key. Verify the fingerprint through a trusted server console or administrator before accepting.

Example on a Linux server:

~~~bash
sudo ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
~~~

The correct fingerprint should match the host key algorithm being offered by the server. Server host keys identify the machine; client user keys identify authorized users.

If you later encounter a host-key changed warning, stop and verify the cause. It could be a legitimate reinstall or a security attack.

Only after independently verifying the change:

~~~bash
ssh-keygen -F 192.168.1.100
ssh-keygen -R 192.168.1.100
~~~

For a nonstandard port, the known_hosts entry may use host and port in the form [192.168.1.100]:2222. Quote that value when passing it to ssh-keygen.

Never use StrictHostKeyChecking=no as a routine solution to fingerprint errors. ssh-keyscan alone cannot prove the scanned key is authentic.

## 11. Secure the Linux SSH server

Configuration files are different:

- Client: ~/.ssh/config — your connection shortcuts.
- Server: /etc/ssh/sshd_config — incoming connections and authentication.
- Server snippets: /etc/ssh/sshd_config.d/ — if included by the main file.

Keep an existing working session and recovery console. Verify key authentication and sudo before disabling passwords.

Example snippet for a simple key-only server (not an MFA server):

~~~text
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no
MaxAuthTries 4
~~~

| Directive | Meaning |
|---|---|
| PermitRootLogin no | Disallow direct root SSH login. |
| PubkeyAuthentication yes | Permit public key authentication. |
| PasswordAuthentication no | Disallow password authentication. |
| KbdInteractiveAuthentication no | Disallow keyboard-interactive methods; do not enable this restriction if your MFA needs them. |
| PermitEmptyPasswords no | Do not accept empty login passwords. |
| MaxAuthTries | Maximum authentication attempts per connection. |

Back up existing settings, inspect Include order and Match sections, and place reviewed settings in a supported drop-in such as 00-local.conf. Like the client, most server directives use the first obtained value. Do not assume the last-numbered drop-in always overrides earlier files.

~~~bash
sudo sshd -t
sudo sshd -T
~~~

sshd -t validates syntax. sshd -T displays effective settings; use the relevant -C connection parameters for Match rules.

Then reload the appropriate unit:

~~~bash
# Ubuntu / Debian
sudo systemctl reload ssh
# RHEL family
sudo systemctl reload sshd
~~~

Open a new SSH session, explicitly test key authentication and sudo, and confirm access before closing the old one. If anything fails, restore the original configuration and reload from the working session or console.

Firewall: UFW and firewalld are common options on Linux, but do not blindly enable or change them remotely. Allow the real SSH port from your management IP/subnet first, then test new connections. See your Linux server security checklist for the full safe firewall sequence.

## 12. Windows as an SSH server (optional)

You only need this section if you want incoming connections to Windows, not if Windows is just your SSH client.

On a supported Windows edition, in an elevated PowerShell:

~~~powershell
Get-WindowsCapability -Online -Name OpenSSH.Server*
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
Get-Service sshd
~~~

Installation normally creates an inbound firewall rule for TCP 22. Check it and restrict it to your authorized management network as needed:

~~~powershell
Get-NetFirewallRule -Name OpenSSH-Server-In-TCP
~~~

If the rule does not exist, follow the Microsoft installation instructions and create a narrowly scoped rule. Do not expose the service unnecessarily.

Windows server configuration is normally C:\ProgramData\ssh\sshd_config. The default shell is commonly cmd.exe unless the administrator sets another supported shell.

For a standard Windows user, put your public key in that user's .ssh\authorized_keys, with restricted ACLs. Default Windows server configuration generally routes local administrator group members to C:\ProgramData\ssh\administrators_authorized_keys instead. Inspect the actual Match section.

The administrator key file must be protected; Microsoft documents limiting ACLs to Administrators and SYSTEM. Do not use Linux chmod on ordinary Windows NTFS paths. Inspect using icacls and follow the official key management guide for your account type and localized group names.

Validate the installed server configuration before changing it and restart sshd only with recovery access. Windows supports a subset of OpenSSH server directives; check the actual Windows version.

## 13. Transfer files — SCP and SFTP

With your saved alias:

~~~bash
scp report.md home-server:~/
scp home-server:~/report.md .
scp -r local-folder home-server:~/
~~~

The colon separates host from the remote path. A dot means the current local directory. Use -P (uppercase) for scp/sftp port, unlike ssh -p.

Windows absolute paths:

~~~powershell
scp "$HOME\Documents\report.md" home-server:~/
scp home-server:~/report.md "$HOME\Downloads\"
~~~

Specific key and port:

~~~bash
scp -i ~/.ssh/home_key -P 2222 report.md charles@192.168.1.100:~/
~~~

Use only paths and accounts authorized for the transfer. scp does not automatically grant access to protected remote directories such as /etc. Transfer to an appropriate user-owned directory first and make deliberate administrator changes on the remote host if needed.

Interactive SFTP:

~~~bash
sftp home-server
~~~

| SFTP command | Purpose |
|---|---|
| pwd | Show remote working directory. |
| lpwd | Show local working directory. |
| ls / lls | List remote/local directory contents. |
| cd / lcd | Change remote/local directory. |
| put file | Upload a local file. |
| get file | Download a remote file. |
| mkdir dir | Create a remote directory. |
| exit | Close session. |

## 14. Secure local port forwarding

A local SSH tunnel is convenient when a private web application on your Linux server listens on localhost:8000, and you want to view it on your laptop without publishing that application port.

~~~bash
ssh -N -o ExitOnForwardFailure=yes -L 127.0.0.1:8080:127.0.0.1:8000 home-server
~~~

Open http://127.0.0.1:8080 on your laptop while the SSH connection remains open.

~~~text
Laptop browser :8080
        |
        | encrypted SSH connection
        v
Remote server localhost:8000
~~~

-L format: local-bind-address:local-port:destination-address:destination-port. The destination is reached from the remote server. -N means no remote shell. ExitOnForwardFailure makes setup fail if the requested forwarding cannot be established; it does not guarantee that every subsequent connection to the destination succeeds.

Keep the local bind address at 127.0.0.1 so other LAN users do not receive access. The SSH server must permit this forwarding. Close the terminal or use Ctrl+C to stop the tunnel. Do not use forwarding to bypass network or access policies.

You can also tunnel to a private database from your own authorized client using the appropriate port, credentials and approved server configuration. Prefer managed private access rather than exposing databases publicly.

## 15. Jump hosts and multiple servers

A jump host is an authorized intermediary used to reach a private server. Example:

~~~sshconfig
Host bastion
    HostName bastion.example.test
    User charles
    IdentityFile ~/.ssh/bastion_key
    IdentitiesOnly yes

Host private-node
    HostName 10.0.0.20
    User charles
    IdentityFile ~/.ssh/node_key
    IdentitiesOnly yes
    ProxyJump bastion
~~~

Then:

~~~bash
ssh private-node
~~~

The same idea can be configured with ssh -J bastion charles@10.0.0.20. Your laptop authenticates to both hosts; the bastion must permit the intended forwarding and reach the private destination. Verify host keys for both. You generally do not need agent forwarding or to copy your private key onto the bastion.

For your Kubernetes lab, use aliases to administer the control-plane and workers separately. SSH access to a node is different from kubectl access to the cluster API; kubeconfig, API endpoint and Kubernetes RBAC govern kubectl.

## 16. SSH with Git

Git hosting services often support Git over SSH. Generate a separate key if appropriate and use the provider's trusted instructions to add its PUBLIC key to your account.

Example GitHub test:

~~~bash
ssh -T git@github.com
~~~

Verify the provider's published host-key fingerprints first. A successful authentication message may say shell access is unavailable; that is normal for a Git-only endpoint.

A dedicated Git configuration section:

~~~sshconfig
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_key
    IdentitiesOnly yes
~~~

The remote user for GitHub SSH is git, not your GitHub account username. Example clone:

~~~bash
git clone git@github.com:YOUR_ACCOUNT/YOUR_REPOSITORY.git
~~~

Use scoped deploy keys or other approved credentials on production servers; do not copy your laptop's personal private key to every node.

## 17. Troubleshooting — check one layer at a time

| Error or symptom | What to check |
|---|---|
| Connection timed out | IP/DNS, router/VPN, firewall and routing. |
| Connection refused | Server service running and correct listening port? |
| Permission denied (publickey) | Remote username, exact identity file, authorized_keys and permissions. |
| Too many authentication failures | Use a specific IdentityFile and IdentitiesOnly yes. |
| Bad permissions on private key | Restrict Unix permissions or Windows ACLs; do not share the key. |
| Host key verification failed | Verify server fingerprint and investigate mismatches. |
| Could not resolve hostname | Correct DNS/IP or client config alias and filename. |
| Agent has no identities | Start the correct agent and add the intended key. |
| Password requested | Key may not be accepted or key file may be passphrase-protected; inspect verbose output. |
| Tunnel fails | Server forwarding policy, destination reachability and local port availability. |

Windows client:

~~~powershell
Get-Command ssh
Test-NetConnection 192.168.1.100 -Port 22
ssh -G home-server
ssh -vvv home-server
Get-Service ssh-agent
ssh-add -l
~~~

Linux client:

~~~bash
ip route
ssh -G home-server
ssh -vvv home-server
ssh-add -l
~~~

Linux server (use the relevant unit):

~~~bash
sudo ss -lntp
sudo sshd -t
sudo journalctl -u ssh --since today
sudo journalctl -u sshd --since today
~~~

Windows server:

~~~powershell
Get-Service sshd
Get-NetTCPConnection -State Listen -LocalPort 22
Get-WinEvent -LogName OpenSSH/Operational -MaxEvents 20
~~~

Windows OpenSSH may log elsewhere if configured to use file logging. Diagnostic output can contain usernames, IP addresses, hostnames and paths. Never share actual private keys.

## 18. Recommended workflow for your Windows laptop

1. Install or verify OpenSSH Client.
2. Generate one named key pair for your home server and another if needed for Git or cluster administration.
3. Protect the private key with a passphrase and an appropriate ACL.
4. Copy only the public key to the remote account's authorized_keys.
5. Verify the remote host key and test key-based login.
6. Add a named Host section in $HOME\.ssh\config.
7. Enable ssh-agent if you want convenient passphrase handling.
8. Connect with ssh home-server.
9. Use scp or sftp for file transfer.
10. Secure server SSH and firewall settings only after testing a second administrative session.
11. Maintain backups, revoke keys when access is no longer needed, and review authorized_keys periodically.

### Remember these distinctions

| Concept | Simple meaning |
|---|---|
| Private key | Your proof of identity; keep it secret. |
| Public key | Information you authorize on the remote server. |
| Host key | Server's identity; verify it. |
| SSH config | Saved connection settings and shortcuts. |
| SSH agent | Convenient key management. |
| sshd_config | Rules controlling incoming SSH connections. |
| Firewall | Controls network reachability. |
| sudo | Controls privilege escalation after login. |

## Official references

- Microsoft OpenSSH installation: https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_install_firstuse
- Microsoft key management: https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_keymanagement
- Microsoft server configuration: https://learn.microsoft.com/en-us/windows-server/administration/openssh/openssh_server_configuration
- OpenSSH client manual: https://man.openbsd.org/ssh
- OpenSSH config manual: https://man.openbsd.org/ssh_config
- OpenSSH server manual: https://man.openbsd.org/sshd_config
- Ubuntu OpenSSH server: https://documentation.ubuntu.com/server/how-to/security/openssh-server/

The commands are reference examples, not changes made to your laptop or server. OpenSSH version, permissions, system services and network policies may differ by installation. Inspect local documentation (man ssh, man ssh_config, ssh -V) before applying advanced settings.
