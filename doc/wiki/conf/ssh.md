# SSH Configuration for Zelta

Zelta relies on SSH for communication between replication partners. This document covers SSH configuration from basic key setup through advanced features like agent forwarding, jump hosts, and connection multiplexing.

As of version 1.1, **Zelta does not need to be installed on replication partners**. You can run Zelta from a dedicated bastion host that orchestrates replication between remote systems. This architecture provides exceptional security and operational flexibility.

## Configuration Goals

This guide will help you set up:

- **Network line-of-sight** between replication partners (including VPN or jump hosts if needed)
- **Consistent DNS resolution** between all systems
- **SSH key-based authentication** with appropriate access controls
- **SSH ControlMaster** for connection multiplexing and performance
- **Agent forwarding** for a secure Zelta Bastion (optional but recommended)

## Prerequisites

Before configuring SSH, ensure you have:

1. ZFS delegation configured on source and target systems (see [ZFS Allow Configuration](https://zelta.space/docs/conf/zfs-allow/))
2. Network connectivity between systems
3. A dedicated user account for backups (we'll use `backupuser` throughout this guide)

### Quick ZFS Delegation Reference

For OpenZFS 2.4+ and FreeBSD 15+:

**On the source system:**
```sh
# If any dataset is unencrypted, use send instead of send:raw
zfs allow -u backupuser hold,send:raw,bookmark,snapshot sink
```

**On the target system:**
```sh
zfs allow -u backupuser receive:append,create,mount,readonly,canmount,clone,rename,volmode,compression,recordsize tank/Backups
```

**Note:** Older releases, including FreeBSD 14, do not support `receive:append` or `send:raw`. On these systems, grant plain `receive` and `send` on the smallest dataset tree. Consult the [ZFS Allow Configuration](https://zelta.space/docs/conf/zfs-allow/) documentation for platform-specific guidance.

## Basic SSH Key Setup

If you're new to SSH key authentication, here's a minimal configuration to get started.

### Generate an SSH Key Pair

On the system where you'll run Zelta (your bastion or management host):

```sh
ssh-keygen -t ed25519 -C "zelta-backup-key"
```

Follow the prompts. For automated replication, you may choose to use a passphrase-protected key with `ssh-agent`, or an unprotected key in a secure environment.

### Copy the Key to Remote Systems

Use `ssh-copy-id` to install your public key on each replication partner:

```sh
# Copy to source system
ssh-copy-id backupuser@source

# Copy to target system
ssh-copy-id backupuser@target
```

### Test Basic Connectivity

Verify you can connect without a password:

```sh
ssh backupuser@source
ssh backupuser@target
```

If you can authenticate successfully, you're ready to proceed.

For more detailed SSH setup guidance, see the [OpenSSH documentation](https://www.openssh.com/manual.html) or your operating system's handbook.

## The Zelta Bastion Architecture

A Zelta Bastion is a dedicated, locked-down system that orchestrates replication between remote hosts without storing SSH keys on the replication partners themselves. This architecture provides several advantages:

- **Centralized control**: All replication logic runs from a single, auditable system
- **Minimal attack surface**: Replication partners don't need SSH keys or Zelta installed
- **Flexible topology**: The bastion doesn't need to be a replication source or target
- **Enhanced security**: SSH keys never leave the bastion, and agent forwarding eliminates key storage on partners

### Understanding Replication Direction

For a routine `zelta backup` between two remote hosts, the bastion contacts **both** endpoints directly. It runs `zfs get` and `zfs list` to plan the backup. It may also run `zfs snapshot` on the source, `zfs create` for missing parents on the target, and `zfs bookmark` on the source if you enable `--bookmark`.

Replication direction determines where the **stream pipeline** runs:

| Mode | Pipeline runs on | SSH command requested on the second hop |
| --- | --- | --- |
| Pull (default) | Target | Target → source: `zfs send …` |
| Push (`--push`) | Source | Source → target: `zfs recv …` |
| Proxy (`--sync-direction=0`) | Bastion | None. The stream passes through the bastion. |

### Restricting backup access to the bastion

**Use SSH restrictions in addition to `zfs allow`.** On each endpoint, delegate only the permissions the backup user needs on the datasets it backs up or receives. SSH restrictions further limit where a key can be used and which commands it can run.

If **every SSH connection must originate on the bastion**, use proxy mode and restrict the backup keys on both hosts with `from="BASTION_IP"` in `authorized_keys`. No agent forwarding is needed.

To **keep the stream off the bastion**, use pull and give the target a narrower path to the source. For example, on the source, use separate `authorized_keys` entries for the bastion and the target:

```
from="192.0.2.10",restrict ssh-ed25519 AAAA... bastion
from="192.0.2.20",restrict,command="/usr/local/libexec/zelta-send-only" ssh-ed25519 AAAA... pull
```

Here `.10` is the bastion and `.20` is the target, as seen by the source. `restrict` disables forwarding and PTY allocation but **does not limit commands**. The first key can run commands as the backup user.

`zelta-send-only` is a site-supplied wrapper. It must validate the requested operation, flags and dataset arguments in `SSH_ORIGINAL_COMMAND` and execute `zfs send` with validated arguments. Never pass a prefix-matched command to `eval` or `sh -c`. For push, apply the equivalent restriction on the target for `zfs recv` (the spelling Zelta uses).

### SSH Agent Forwarding: The Secret Sauce

Agent forwarding keeps private keys on the bastion, but the host with access to the forwarded socket can use the agent while connected. Forward a dedicated backup agent only to the host that initiates the second hop: the target for pull, or the source for push.

### Configuring Agent Forwarding

#### On the Bastion

Add to `~/.ssh/config`:

```
Host target
  ForwardAgent yes
```

Start your SSH agent and add your key:

```sh
eval $(ssh-agent)
ssh-add ~/.ssh/id_ed25519
```

#### On Replication Partners

For pull, check `/etc/ssh/sshd_config` on the target. If the bastion's key there uses `restrict`, add `agent-forwarding` to that key's options to permit forwarding.

```
Match User backupuser
  AllowAgentForwarding yes
```

Reload the SSH daemon:

```sh
# FreeBSD
service sshd reload

# Linux (systemd)
systemctl reload sshd

# Linux (init)
/etc/init.d/ssh reload
```

### Testing the Bastion Flow

The key test is verifying that the target can reach the source using your bastion's forwarded credentials.

**For pull replication** (target pulls from source):

From the bastion, test the second hop with a dry-run send of an existing snapshot:

```sh
ssh backupuser@target 'ssh -o BatchMode=yes backupuser@source zfs send -n sink/dataset@existing'
```

This tests the target's ability to reach the source without transferring data. It does not test ZFS permissions: `zfs send -n` succeeds even with no grants. `ssh -J target source` instead runs the SSH client on the bastion.

**Test with Zelta:**

```sh
zelta match backupuser@source:sink/dataset backupuser@target:tank/Backups/dataset
```

`zelta match` tests the bastion's direct access to both dataset trees. It does not exercise the second hop or test receive permissions.

## Network Line-of-Sight and Jump Hosts

Replication partners need network connectivity to each other. This can be direct connectivity, a VPN, or SSH jump hosts (ProxyJump).

### SSH Jump Hosts (ProxyJump)

SSH jump hosts provide an alternative to VPNs with excellent performance characteristics. In our testing, ProxyJump outperformed all tested VPN solutions including WireGuard for ZFS replication workloads.

To configure a jump host, add to your `~/.ssh/config`:

```
Host *.internal
  ProxyJump jumphost.example.com
```

Or for a specific host:

```
Host target
  Hostname 10.2.19.77
  User backupuser
  ProxyJump jumphost.example.com
```

With this configuration, `ssh target` automatically routes through the jump host.

Jump hosts can be chained:

```
Host target
  ProxyJump bastion.example.com,internal-jump.local
```

### VPN Considerations

If you prefer VPNs, ensure:

- All replication partners can resolve each other's hostnames
- MTU is configured appropriately for your datasets
- The VPN software doesn't interfere with ZFS send/receive streams

## Performance Optimization

### Fast Encryption Protocols

SSH cipher selection can significantly impact replication performance. Modern CPUs often include hardware acceleration for AES encryption (AES-NI on x86_64).

Add to `~/.ssh/config`:

```
Host *
  Ciphers aes128-ctr,aes256-ctr
  KexAlgorithms curve25519-sha256,curve25519-sha256@libssh.org,ecdh-sha2-nistp256
  MACs umac-128-etm@openssh.com,hmac-sha2-256-etm@openssh.com
  Compression no
```

**Note on compression:** ZFS datasets are typically already compressed. SSH compression adds CPU overhead with minimal benefit for ZFS replication. We recommend leaving it disabled.

### SSH ControlMaster

ControlMaster allows SSH to reuse existing connections, dramatically reducing the overhead of Zelta's "look before you leap" approach. Since Zelta makes multiple SSH calls per operation, ControlMaster provides substantial performance improvements.

Add to `~/.ssh/config`:

```
Host *
  ControlMaster auto
  ControlPath ~/.ssh/cm-%r@%h:%p
  ControlPersist 5m
```

This configuration:

- Automatically creates multiplexed connections (`ControlMaster auto`)
- Stores connection sockets in `~/.ssh/` with a unique name per connection
- Keeps connections alive for 5 minutes after the last session closes (`ControlPersist 5m`)

Adjust `ControlPersist` based on your replication frequency. For `zelta policy` loops running every 5 minutes, a 5-10 minute persist time works well.

## Example Complete Configuration

Here's a complete `~/.ssh/config` for a Zelta Bastion:

```
# Global defaults
Host *
  ControlMaster auto
  ControlPath ~/.ssh/cm-%r@%h:%p
  ControlPersist 10m
  Ciphers aes128-ctr,aes256-ctr
  KexAlgorithms curve25519-sha256,ecdh-sha2-nistp256
  MACs umac-128-etm@openssh.com,hmac-sha2-256-etm@openssh.com
  Compression no

# Internal network via jump host
Host *.internal
  ProxyJump jumphost.example.com
  User backupuser

# Specific replication partners
Host source
  Hostname source.internal
  User backupuser

Host target
  Hostname target.internal
  User backupuser
  ForwardAgent yes
```

## Getting Help

If you encounter issues with SSH configuration:

1. **Test basic connectivity** first: `ssh -v backupuser@host` (verbose output helps diagnose issues)
2. **Verify ZFS permissions**: `zfs allow dataset` shows delegated permissions
3. **Check agent forwarding**: `ssh-add -l` should show your key on the bastion
4. **Test both endpoints**: `zelta match` checks the bastion's access to each side. It does not test the second hop; see [Testing the Bastion Flow](#testing-the-bastion-flow)

For Zelta-specific questions, see:

- [Zelta Documentation](https://zelta.space/docs/)
- [GitHub Issues](https://github.com/bell-tower/zelta/issues)
- [Bell Tower Contact Form](https://belltower.it/contact/)

For SSH-specific questions, consult:

- `man ssh_config` - SSH client configuration
- `man sshd_config` - SSH server configuration
- [OpenSSH Documentation](https://www.openssh.com/manual.html)
