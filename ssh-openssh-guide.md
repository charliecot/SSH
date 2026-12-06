# SSH and OpenSSH: How the Pieces Fit Together

## 1. SSH vs OpenSSH

- **SSH (Secure Shell)** is a *protocol*: a standard way to open an encrypted channel between two machines so you can log in, run commands, transfer files, and tunnel network traffic safely over an untrusted network.
- **OpenSSH** is the most widely used *implementation* of that protocol. It ships by default on Linux, macOS, and modern Windows. When you type `ssh`, `ssh-keygen`, or `ssh-copy-id`, you are almost certainly using OpenSSH.

OpenSSH is a suite of programs, not a single tool:

| Program | Side | Role |
|---|---|---|
| `ssh` | Client | Connects to a remote machine |
| `sshd` | Server | Daemon that listens for connections (default port 22) |
| `ssh-keygen` | Client | Creates and manages key pairs |
| `ssh-copy-id` | Client | Installs your public key on a server |
| `ssh-agent` / `ssh-add` | Client | Holds decrypted private keys in memory so you type the passphrase once |
| `scp` / `sftp` | Client | File transfer over SSH |

## 2. The Big Picture: How the Commands Relate

The commands in this guide form one workflow:

```
 YOUR MACHINE (client)                        REMOTE MACHINE (server)
 ---------------------                        -----------------------
 1. ssh-keygen          --creates-->  private key (~/.ssh/id_ed25519)
                                      public key  (~/.ssh/id_ed25519.pub)

 2. ssh-copy-id         --copies public key-->  ~/.ssh/authorized_keys

 3. ssh user@host       --connects-->  sshd reads /etc/ssh/sshd_config,
                                       checks authorized_keys, lets you in

 4. ssh -L / ssh -J     --variations of step 3 (tunnels, jump hosts)
```

In plain words:

1. **`ssh-keygen`** makes you a key pair: a private key (secret, never shared) and a public key (safe to share).
2. **`ssh-copy-id`** puts the public key on the server, saying "this key is allowed to log in as this user."
3. **`ssh`** connects. The server proves its identity, then challenges you to prove you hold the private key matching an authorized public key.
4. **`sshd_config`** is the server's rulebook. It decides whether key logins, password logins, root logins, tunnels, and so on are permitted at all.

## 3. The Commands Explained

### 3.1 Create a key pair

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

| Part | Meaning |
|---|---|
| `ssh-keygen` | The key generation tool |
| `-t ed25519` | Key **t**ype. Ed25519 is a modern elliptic-curve algorithm: fast, small keys, strong security. Preferred over older RSA for new keys |
| `-C "you@example.com"` | A **C**omment label stored in the public key. It does not affect security; it just helps you identify the key later |

What happens:
- You are asked where to save it (default `~/.ssh/id_ed25519`) and for a **passphrase**. Use one: it encrypts the private key on disk.
- Two files are created:
  - `~/.ssh/id_ed25519` is the **private key**. Never share it or copy it into tickets, chats, or repos.
  - `~/.ssh/id_ed25519.pub` is the **public key**. Safe to share.

### 3.2 Install the public key on the server

```bash
ssh-copy-id user@host
```

- Logs in to `host` as `user` (using the password, this one time) and **appends your public key** to `~/.ssh/authorized_keys` on the server.
- Creates `~/.ssh` and `authorized_keys` with the right permissions if missing.
- Use `-i ~/.ssh/other_key.pub` to specify a particular key.

Equivalent manual method (if `ssh-copy-id` is unavailable):

```bash
cat ~/.ssh/id_ed25519.pub | ssh user@host \
  'mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys'
```

Required permissions on the server (sshd refuses keys if these are too open):

| Path | Mode |
|---|---|
| `~/.ssh/` | `700` |
| `~/.ssh/authorized_keys` | `600` |
| Home directory | not writable by group/others |

### 3.3 Connect

```bash
ssh user@host
```

- `user` is the account on the remote machine; `host` is a hostname or IP.
- Add `-p 2222` if the server listens on a non-default port.
- Add `-i ~/.ssh/other_key` to choose a specific private key.
- Add `-v` (or `-vvv`) for debug output when something fails.

On first connect you will see a **host key fingerprint** prompt. Accepting stores it in `~/.ssh/known_hosts`. If it later changes unexpectedly, SSH warns you loudly: this can indicate a man-in-the-middle attack, or simply a rebuilt server.

### 3.4 Local port forwarding (tunnel)

```bash
ssh -L 8080:localhost:80 user@host
```

Format: `-L [local_port]:[target_host]:[target_port]`

| Part | Meaning |
|---|---|
| `8080` | Port opened on **your** machine |
| `localhost:80` | Destination, **as seen from the server** |
| `user@host` | The SSH server that carries the traffic |

Effect: opening `http://localhost:8080` on your machine sends traffic through the encrypted SSH connection to `host`, which connects to port 80 on itself.

Common use: reaching a service that is not exposed publicly, for example a database:

```bash
ssh -L 5433:db.internal:5432 user@bastion
# then connect your DB client to localhost:5433
```

Useful flags: `-N` (do not open a shell, just forward) and `-f` (run in background).

> Note: this setting only works if the server's `sshd_config` allows it (`AllowTcpForwarding`, see section 4).

### 3.5 Connect through a jump host (bastion)

```bash
ssh -J jump@bastion user@internal-host
```

- `-J` means **ProxyJump**: first connect to `bastion`, then from there to `internal-host`, in one command.
- Your private key stays on your machine; it is not copied to the bastion.
- Chain multiple hops with commas: `-J a@hop1,b@hop2 user@target`.

Equivalent permanent config in `~/.ssh/config`:

```
Host internal
    HostName internal-host
    User user
    ProxyJump jump@bastion
```

Then simply: `ssh internal`.

## 4. `sshd_config` Explained

`/etc/ssh/sshd_config` is the **server's** configuration file, read by the `sshd` daemon. It controls how the machine accepts SSH connections. (Do not confuse it with `~/.ssh/config`, which only affects connections *you* make outward.)

Rules of the file:
- One directive per line: `Keyword value`. Lines starting with `#` are comments.
- Many systems also load `/etc/ssh/sshd_config.d/*.conf` via an `Include` line. For most directives, **the first value found wins**, so an early include file can override what you wrote later.
- Changes apply only after reloading `sshd`.

### 4.1 Network and identity

| Directive | Meaning | Typical value |
|---|---|---|
| `Port` | TCP port sshd listens on. Changing it reduces scan noise but is not real security | `22` |
| `ListenAddress` | Which local IP address(es) to listen on. Useful to bind only to a private interface | `0.0.0.0` / a specific IP |
| `AddressFamily` | `inet` (IPv4), `inet6` (IPv6), or `any` | `any` |
| `HostKey` | Path to the server's private host key(s), which prove the server's identity to clients | `/etc/ssh/ssh_host_ed25519_key` |

### 4.2 Authentication

| Directive | Meaning | Recommended |
|---|---|---|
| `PubkeyAuthentication` | Allow login with public/private key pairs | `yes` |
| `PasswordAuthentication` | Allow login with passwords | `no` (once keys work) |
| `KbdInteractiveAuthentication` | Keyboard-interactive prompts (often used for password/2FA through PAM) | `no` unless using MFA |
| `PermitEmptyPasswords` | Allow accounts with empty passwords | `no` |
| `AuthorizedKeysFile` | Where per-user public keys are looked up | `.ssh/authorized_keys` |
| `UsePAM` | Use the Pluggable Authentication Modules stack (account rules, MFA, session setup) | `yes` on most Linux distros |
| `PermitRootLogin` | Whether `root` may log in directly. Values: `yes`, `no`, `prohibit-password` (keys only), `forced-commands-only` | `no` |

### 4.3 Who may log in

| Directive | Meaning |
|---|---|
| `AllowUsers` | Only these users may log in (e.g. `AllowUsers deploy alice`) |
| `AllowGroups` | Only members of these groups may log in |
| `DenyUsers` / `DenyGroups` | These users/groups are always refused |

If any `Allow*` directive is set, everyone not listed is denied. This is a strong, simple control.

### 4.4 Abuse limits

| Directive | Meaning | Example |
|---|---|---|
| `MaxAuthTries` | Failed authentication attempts allowed per connection | `3` |
| `LoginGraceTime` | Seconds allowed to complete login before the connection is dropped | `30` |
| `MaxSessions` | Max multiplexed sessions per connection | `10` |
| `MaxStartups` | Limits concurrent unauthenticated connections (protects against floods), e.g. `10:30:60` | `10:30:60` |
| `ClientAliveInterval` | Seconds of silence before the server pings the client | `300` |
| `ClientAliveCountMax` | Unanswered pings before the client is disconnected | `2` |

### 4.5 Features and forwarding

| Directive | Meaning | Hardened value |
|---|---|---|
| `AllowTcpForwarding` | Whether clients may create tunnels (`-L`, `-R`). Needed for the `-L` example in 3.4 | `yes` where tunnels are required, otherwise `no` |
| `GatewayPorts` | Whether forwarded ports may be reached by other machines, not just localhost | `no` |
| `X11Forwarding` | Forward graphical (X11) applications | `no` |
| `AllowAgentForwarding` | Whether `ssh -A` agent forwarding is allowed | `no` unless needed |
| `PermitTunnel` | Layer-2/3 VPN-style tunnel devices | `no` |
| `Subsystem sftp` | Enables the SFTP file transfer service, e.g. `Subsystem sftp /usr/lib/openssh/sftp-server` | keep enabled if needed |

> A jump host (`ssh -J`) relies on TCP forwarding being permitted **on the bastion**, so `AllowTcpForwarding` must not be `no` there.

### 4.6 Logging and messages

| Directive | Meaning |
|---|---|
| `LogLevel` | Detail of logs. `INFO` is the default; `VERBOSE` also logs the key fingerprint used per login (useful for auditing) |
| `SyslogFacility` | Which syslog facility to log to (usually `AUTH`) |
| `Banner` | File whose text is shown before login (legal/warning notices) |
| `PrintMotd` | Show the message of the day after login |

### 4.7 `Match` blocks: per-user or per-address rules

```
Match User backup
    ForceCommand internal-sftp
    AllowTcpForwarding no
    X11Forwarding no

Match Address 10.0.0.0/8
    PasswordAuthentication yes
```

Everything after a `Match` line applies only when the condition is true, until the next `Match` or the end of file. Place `Match` blocks **at the end** of the file.

### 4.8 A reasonable hardened baseline

```
Port 22
PermitRootLogin no
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitEmptyPasswords no
AllowUsers deploy alice
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
AllowAgentForwarding no
LogLevel VERBOSE
```

## 5. Runbook: Safely Changing `sshd_config`

**Purpose:** Apply an SSH server change without locking yourself out.

**Prerequisites:** Working key-based login already confirmed; sudo access; a second way in (console or cloud serial console) if possible.

**Steps**

1. Back up the current file:
   ```bash
   sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak.$(date +%F)
   ```
2. Edit the file:
   ```bash
   sudo nano /etc/ssh/sshd_config
   ```
3. Validate the syntax (no output means OK):
   ```bash
   sudo sshd -t
   ```
4. See the settings actually in effect (after includes and `Match` rules):
   ```bash
   sudo sshd -T | grep -Ei 'passwordauthentication|permitrootlogin|allowusers'
   ```
5. Reload the daemon (existing sessions stay alive):
   ```bash
   sudo systemctl reload sshd     # on Debian/Ubuntu the unit may be named "ssh"
   ```
6. **Keep your current session open.** In a *second* terminal, test a fresh login:
   ```bash
   ssh user@host
   ```
7. Only close the original session once the new login succeeds.

**Verification**
- A key-based login works.
- Password login is refused: `ssh -o PubkeyAuthentication=no user@host` should fail.
- `sudo journalctl -u sshd -n 50` (or `/var/log/auth.log`) shows no errors.

**Rollback**
```bash
sudo cp /etc/ssh/sshd_config.bak.<date> /etc/ssh/sshd_config
sudo sshd -t && sudo systemctl reload sshd
```

## 6. Troubleshooting

| Symptom | Likely cause | What to check |
|---|---|---|
| `Permission denied (publickey)` | Key not installed, wrong user, or bad permissions | `ssh -v user@host`; check `~/.ssh` (700) and `authorized_keys` (600) on the server |
| Still asked for a password | Key not offered or not accepted | `ssh -i ~/.ssh/id_ed25519 -v ...`; confirm `PubkeyAuthentication yes` |
| `Connection refused` | sshd not running, wrong port, or firewall | `systemctl status sshd`; confirm `Port`; check firewall rules |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | Server rebuilt, or possible interception | Verify with the server owner, then `ssh-keygen -R host` |
| Tunnel (`-L`) fails | Forwarding disabled | Check `AllowTcpForwarding` on the server |
| Jump host (`-J`) fails | Bastion blocks forwarding or you lack access to the target | Test `ssh bastion` first, then the hop from the bastion |
| Setting seems ignored | Overridden by an included file or `Match` block | `sudo sshd -T` shows the effective value |

## 7. Cheat Sheet

```bash
ssh-keygen -t ed25519 -C "you@example.com"   # create key pair
ssh-copy-id user@host                        # install public key on server
ssh user@host                                # connect
ssh -p 2222 user@host                        # connect on a custom port
ssh -L 8080:localhost:80 user@host           # local port forward
ssh -J jump@bastion user@internal-host       # connect via jump host
ssh-add ~/.ssh/id_ed25519                    # load key into agent
scp file.txt user@host:/tmp/                 # copy a file
sudo sshd -t                                 # validate server config
sudo sshd -T                                 # show effective server config
```

## 8. Security Notes

- Protect the private key with a passphrase; never share or commit it.
- Prefer key authentication and disable passwords once keys are working.
- Disable direct root login; use a normal user plus `sudo`.
- Limit who can connect (`AllowUsers` / `AllowGroups`) and, where possible, restrict by network (firewall or `ListenAddress`).
- Remove public keys from `authorized_keys` when people leave or devices are retired.
- Keep OpenSSH updated.
