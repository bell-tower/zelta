# ZFS Allow Delegation for Zelta

Zelta is designed to run without root. With ZFS delegation (`zfs allow`) and SSH, you can give each operational user only the permissions required for its job.

This is not just convenience. It is the security model: production, backup, twin failover, snapshot scheduling, retention, and emergency recovery can be different roles with different keys, different cron jobs, and different ZFS permissions.

## The Role Model

The safest Zelta deployments separate duties by user account. Small sites may combine roles, but the model is still useful because it shows which permissions are dangerous.

| Role | Job | Typical ZFS permissions |
|------|-----|-------------------------|
| Production Admin | Operate services and perform non-destructive recovery | `snapshot,clone,rename` where needed |
| Snapshot Admin | Create production snapshots and enforce local snapshot policy | `snapshot,destroy` on production snapshots |
| Backup Admin | Replicate production data to backup systems | source: `send:raw,snapshot,hold,bookmark`; target: `receive:append,create,mount,readonly,canmount` plus safe properties |
| Twin Admin | Maintain Zelta Twin failover partners | `send:raw,receive:append,snapshot,hold,bookmark,create,mount,readonly,canmount,clone,rename` on both twin roots |
| Retention Admin | Prune or redact snapshots on backup systems | `destroy` on backup snapshots; sometimes broader `receive` for deliberate rewrites |
| Rescue Admin | Perform emergency recovery and invasive maintenance | case-specific elevated grants such as `clone,rename,promote,destroy` |

Routine backup and twin users should not need root. They also usually should not need plain `receive` if their platform supports `receive:append`.

## Modern Delegation Features

Modern OpenZFS adds two delegation forms that are especially important for Zelta.

### `receive:append`

Available in OpenZFS 2.3.2 and later, and in FreeBSD 15.0 and later.

`receive:append` allows a user to receive new snapshots without granting destructive receive behavior. In practice, this means the user can append backup history but cannot use receive rollback behavior such as `zfs receive -F` to rewrite the target.

Use `receive:append` for routine Zelta backup and Zelta Twin users whenever it is available.

Plain `receive` is still useful for specific high-trust roles:

- Retention or remediation users that intentionally resync or rewrite backup history.
- Emergency recovery users during controlled repair.
- Legacy platforms that do not support `receive:append`.

Do not grant plain `receive` just because a user also needs `clone` and `rename`. Clone and rename make Zelta recovery flexible; `receive:append` keeps replication itself append-only.

### `send:raw`

Available in OpenZFS 2.4.0 and later, and in FreeBSD 15.0 and later.

`send:raw` allows encrypted datasets to be sent in raw encrypted form without granting permission to send decrypted streams. This matters even when the source dataset is mounted and readable by local services.

For encrypted datasets, prefer `send:raw` over plain `send` for backup and twin users. Plain `send` can permit decrypted streams when encryption keys are loaded.

`send:raw` permits only `zfs send --raw`. Zelta sends unencrypted datasets with `-L -c -e` by default, so any unencrypted dataset in the tree needs plain `send`.

Zelta uses raw send by default for encrypted datasets. The delegation still matters because ZFS enforces whether the user is allowed to send a raw or decrypted stream.

## Quick Recipes

Replace the user names and dataset roots with your own. Grant permissions on the smallest dataset tree that covers the job.

### Backup Source

Use this on a production dataset tree that a backup user reads from:

```sh
zfs allow -u backup hold,send:raw,bookmark,snapshot tank/production
```

If any dataset in the tree is unencrypted, or your OpenZFS version lacks `send:raw`, use plain `send`:

```sh
zfs allow -u backup hold,send,bookmark,snapshot tank/production
```

### Backup Target

Use this on a backup root that receives replicas:

```sh
zfs allow -u backup receive:append,create,mount,readonly,canmount,clone,rename,volmode,compression,recordsize tank/backups
```

`readonly` and `canmount` matter for safety. Without them the backup still succeeds with a warning, but the replica is left writable or mountable. Zelta also needs `canmount` to create missing parent datasets.

The important boundary is `receive:append`: the backup user can add new received snapshots but cannot perform destructive receive rewrites.

### Zelta Twin Pair

A Zelta Twin user needs to send and receive on both sides because either side may become active.

On each twin root:

```sh
zfs allow -u twin send:raw,receive:append,snapshot,hold,bookmark,create,mount,readonly,canmount,clone,rename,volmode,compression,recordsize tank/services
```

This supports an asynchronous cluster pattern: the active side creates snapshots and sends; the standby side receives read-only replicas; after failover the direction reverses.

### Retention User

Keep pruning separate from backup replication when possible:

```sh
zfs allow -u retention destroy tank/backups
```

If a retention or remediation role must intentionally rewrite a backup target, grant plain `receive` only to that role, not to the routine backup user.

```sh
zfs allow -u retention receive,destroy tank/backups
```

### Rescue User

Recovery users are intentionally broader, but should still be separate from cron-driven backup users:

```sh
zfs allow -u rescue send:raw,receive:append,snapshot,hold,clone,rename,promote,mount,create tank/services
```

Add `destroy` only when the rescue workflow really needs it.

## Permission Details

`send:raw`
: Send raw streams only. Prefer when every dataset in the tree is encrypted.

`send`
: Send any stream. Needed for unencrypted datasets and legacy systems.

`receive:append`
: Receive new snapshots without destructive receive rewrites. Prefer for routine backup and twin users.

`receive`
: Full receive permission. Reserve for trusted repair, retention, or legacy systems.

`snapshot`
: Create snapshots before replication. Zelta can snapshot only when needed.

`hold`
: Hold snapshots while they are being sent. Required for incremental backups that include intermediate snapshots, which is the default. Without it, the first backup works and the next one fails.

`bookmark`
: Create bookmarks for incremental replication. Needed only with `--bookmark`.

`create`
: Create datasets. Required for every receive.

`mount`
: Required by ZFS for every receive, even though Zelta receives backup filesystems unmounted.

`readonly`
: Set backup targets read-only.

`canmount`
: Keep replicas from mounting automatically, and create missing parent datasets.

`clone`
: Create clones for recovery, inspection, and rotation workflows.

`rename`
: Rename datasets during rotate, revert, and failover workflows.

`volmode`
: Preserve zvol behavior when replicating volumes.

`compression`, `recordsize`
: Preserve or set important performance properties on received datasets.

`destroy`
: Destroy snapshots or datasets. Keep this out of routine backup users.

## Platform Notes

| Platform | `receive:append` | `send:raw` | Notes |
|----------|------------------|------------|-------|
| FreeBSD 15.0+ | Yes | Yes | Preferred baseline for least-privilege Zelta |
| FreeBSD 14 | No | No | Use plain `send` / `receive` on the smallest tree |
| Linux, OpenZFS 2.4.0+ | Yes | Yes | Non-root users cannot mount, but backups are received unmounted |
| Linux, OpenZFS 2.3.2+ | Yes | No | Use plain `send` |
| Older OpenZFS, Illumos | Check locally | Check locally | Use plain `send` / `receive` on the smallest tree |

Run `zfs version` to see which release a host has.

Always test the actual host:

```sh
zfs allow tank/backups
# Then run the following tests as the delegated user, not as root.
```

Older systems may lack `receive:append` or `send:raw`. In that case, use plain `receive` or `send` only for the smallest necessary dataset tree and compensate operationally with separate users, careful SSH keys, and explicit review.

## Testing Delegation

Check current grants:

```sh
zfs allow tank/backups
```

Test as the delegated user, not as root. Start with match (read-only):

```sh
zelta match backup@source:tank/production backup@target:tank/backups/production
```

Then dry-run and verbose backup:

```sh
zelta backup -nv backup@source:tank/production backup@target:tank/backups/production
```

Finally one real backup and verify:

```sh
zelta backup backup@source:tank/production backup@target:tank/backups/production
zelta match backup@source:tank/production backup@target:tank/backups/production
```

A dry run does not prove permissions: `zfs send -n` succeeds even with no grants. Run the backup a second time after a change on the source, because incrementals need `hold`.

If dry-run succeeds but the real run fails, compare the verbose send/receive lines with `zfs allow` on both roots. Zelta usually reports a missing ZFS permission directly; if the error comes from a secondary system, also check SSH, network connectivity, holds, mount behavior, and the dataset root.

## Troubleshooting

### SSH works, ZFS says permission denied

Separate layers:

1. **SSH** — can the user log in and run `zfs list`?
2. **Delegation** — does `zfs allow` on the correct dataset root include the needed permission?
3. **Wrong root** — grants on `tank` do not always cover a different top-level; grants on a child do not cover a sibling.

### `cannot receive: permission denied`

Common causes:

- Missing `receive:append` or legacy `receive` on the target.
- Missing `create` or `mount`. Every receive needs both.
- Grant was applied to the wrong dataset root.
- Expecting destructive receive behavior (`zfs receive -F` style) while only `receive:append` is granted — that is intentional. Use a separate high-trust role with plain `receive` only when rewrite is deliberate.

### `cannot send: permission denied`

Common causes:

- Missing `send:raw` or legacy `send` on the source.
- Only `send:raw` is granted, but the dataset is unencrypted.
- Missing `snapshot` when Zelta needs to create a snapshot.
- Missing `hold` on an incremental backup.
- Missing `bookmark` when using `--bookmark`.

### `cannot mount` or mount-related failures on Linux

Linux mount namespace and delegation differ from FreeBSD. Zelta normally receives backups unmounted with `canmount=noauto` and inherited mountpoints, so it never mounts them, but ZFS still requires the `mount` grant to receive. If a workflow truly must mount as a non-root user, test on that host and prefer a rescue role over expanding the cron backup user.

### zvol replication fails

The receiver probably lacks `volmode`, or the platform does not support delegating it. Grant `volmode` when available.

### Target properties are not preserved

Grant the relevant property permissions on the receiving root:

```sh
zfs allow -u backup readonly,canmount,compression,recordsize,volmode tank/backups
```

### Backup user can destroy too much

Split the role. Keep `destroy` with a retention user, and keep routine replication on `receive:append`.

### Twin failover fails after first promotion

After promotion, the former standby must send and the former active must receive. Twin users need send and receive grants on **both** twin roots, not only the original direction. See [Zelta Twin](/docs/guides/twin/).

## See Also

- [SSH Configuration](/docs/conf/ssh/)
- [Zelta Twin](/docs/guides/twin/)
- [Policy-Based Automatic Backups](/docs/guides/policy/)
- [Simple Backups](/docs/guides/backup/)
- [Rollback & Recovery](/docs/guides/recovery/)
