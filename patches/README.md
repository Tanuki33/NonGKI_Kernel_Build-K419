# Patch inventory

Last checked: **2026-12-01**, against the trees the workflows build from
(vendor kernel `LineaTan` at `f1b931b`, FinaSU driver `v1.8.1` = `652b7bc`).

Every patch is LF-only and BOM-free. Four files that were stored with CRLF line
endings (`KSU_REVERT`, `FIX_APATCH_OPENELA`, `REVERT_ADD_GET_CRED_RCU`,
`SUKISU_DISABLE_BATCH_SID`) were normalised to LF on that date; the hunks are
otherwise unchanged.

## Kernel tree

Applied by the workflow inside `kernel_workspace/android-kernel`, in this order:
`KSU_REVERT` (if enabled) → hooks patch → SUSFS patch → `KSU_EXTRA_PATCH` →
`FIX_APATCH_OPENELA` (later, in the configuration step).

| Patch | Applies on | Selected by | Check |
|---|---|---|---|
| `KSU_REVERT.patch` | kernel tree with the driver cloned into `KernelSU/` | `KSU_REVERT=true` | not verifiable offline (needs the driver clone) |
| `KSU_HOOKS_PATCH.patch` | pristine kernel | `KSU_HOOKS_PATCH=true` (KernelSU-Next) | OK |
| `SUKISU_HOOKS_PATCH.patch` | pristine kernel | `KSU_HOOKS_PATCH_FILE` (SukiSU, no SUSFS) | OK |
| `MIDORISU_SUSFS_4.19.patch` | pristine kernel | `KSU_SUSFS_PATCH_FILE` (MidoriSU) | OK |
| `SUKISU_SUSFS_4.19.patch` | pristine kernel | `KSU_HOOKS_PATCH_FILE` (SukiSU, hooks + SUSFS) | OK |
| `FINASU_419_KERNEL.patch` | pristine kernel | `KSU_EXTRA_PATCH` (FinaSU) | OK |
| `SUSFS_STATFS_GUARD.patch` | **on top of** `MIDORISU_SUSFS_4.19` | `KSU_EXTRA_PATCH` (MidoriSU) | OK in that sequence |
| `SUSFS_DISABLE_MONITOR.patch` | **on top of** `SUKISU_SUSFS_4.19` | `KSU_EXTRA_PATCH` (SukiSU variants) | OK in that sequence |
| `SUSFS_DISABLE_SUS_MOUNT.patch` | **on top of** `SUKISU_SUSFS_4.19` | `KSU_EXTRA_PATCH` (SukiSU no-mount) | OK in that sequence |
| `FIX_APATCH_OPENELA.patch` | kernel `cred` code from an older branch | `FIX_APATCH_OPENELA=true` (off everywhere) | **obsolete** |
| `REVERT_ADD_GET_CRED_RCU.patch` | same | fallback for the above | **obsolete** |

The two APatch patches are superseded by this branch: it has neither
`get_cred_rcu()` in `include/linux/cred.h` nor the `atomic_long_t` credential
counter they revert, so they no longer apply and no config enables them. They
are kept only as history.

## Driver tree

Applied inside the cloned driver (`KSU_DRIVER_PATCH`, then
`KSU_DRIVER_EXTRA_PATCH`).

| Patch | Applies on | Selected by | Check |
|---|---|---|---|
| `FINASU_DRIVER_4.19.patch` | FinaSU `v1.8.1` (`652b7bc`) | `KSU_DRIVER_PATCH` (FinaSU) | OK — 17 files |
| `SUKISU_DRIVER_4.19.patch` | SukiSU `builtin` | `KSU_DRIVER_PATCH` (SukiSU) | not verifiable offline (driver repo unreachable here) |
| `SUKISU_DISABLE_BATCH_SID.patch` | SukiSU `builtin` | `KSU_DRIVER_EXTRA_PATCH` (sukisu-nobatchsid) | not verifiable offline |

`FINASU_DRIVER_4.19.patch` is generated from `finasu-src` on top of `v1.8.1`;
regenerate it with `cmd /c "git diff HEAD > ..."` from that tree so the file
stays LF-only and BOM-free (PowerShell `>` would add a BOM).

## Re-running the check

```sh
git -C <vendor-kernel> worktree add --detach /tmp/pc LineaTan
git -C /tmp/pc apply --check patches/<file>            # standalone
git -C /tmp/pc apply patches/<a> patches/<b>           # sequence
```

Pristine-tree patches were checked one by one; the `SUSFS_*` variants were
checked on top of the patch they modify, which is the only way they can apply.
