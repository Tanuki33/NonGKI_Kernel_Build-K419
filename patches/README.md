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
| `SUKISU_DISABLE_BATCH_SID.patch` | SukiSU `builtin` | `KSU_DRIVER_EXTRA_PATCH` (sukisu-nobatchsid) | not verifiable offline |

`SUKISU_DRIVER_4.19.patch` was **deleted** on 2026-12-01. SukiSU's `builtin`
driver absorbed all three of its fixes in commit `71d8eee` ("Fix compatibility
issues"), so applying it now fails: the file it edits
(`kernel/kernel_includes.h`) no longer exists, and `cpu_spoof.c` / `kpm.c`
already branch on `LINUX_VERSION_CODE` themselves. SukiSU targets therefore
build the driver unpatched.

## KernelSU-Next pin

`config-ksun.env` pins `KERNELSU_TAG` to `8002f622b76d066b2c188cbff3fc04ac05452ac3`
(2026-01-01). Commit `2e595f8` on the same `shockwave` branch turned the driver
into a SUSFS-first build whose `setuid_hook.c` calls `susfs_is_sid_equal()`,
`susfs_zygote_sid`, `susfs_set_sid()` and `KERNEL_ZYGOTE_DOMAIN` with no
`#ifdef CONFIG_KSU_SUSFS` around them, so every later revision needs a kernel
SUSFS port exposing exactly that API — which none of the patches here provide
(MidoriSU's and SukiSU's backports have `susfs_set_current_proc_umounted` but
not `susfs_set_sid`/`susfs_is_sid_equal`). The pin is what keeps the ksun target
buildable; bump it only together with such a port.

`FINASU_DRIVER_4.19.patch` is generated from `finasu-src` on top of `v1.8.1`;
regenerate it with `cmd /c "git diff HEAD > ..."` from that tree so the file
stays LF-only and BOM-free (PowerShell `>` would add a BOM).

## MidoriSU freshness

MidoriSU is deliberately **not pinned**: `config-midori.env` sets only
`KERNELSU_REPO_BRANCH=xx`, and `scripts/setup-ksu.sh` clones that branch at its
tip on every build. As of 2026-12-01 the tip is `ec3957a` *"de-inlined susfs"*
(committed 2026-11-30); the previous known working revision is `f965e9a`
(2026-11-24). Both are recorded in `config-midori.env` — roll back by putting a
hash in `KERNELSU_REPO_BRANCH`, which the setup script resolves with a full
clone plus a detached checkout.

That commit moved the SUSFS integration into the driver (its own `Kconfig`
menu, `susfs_init()`, `susfs_set_batch_sid()`, the monitor and uid-filter
calls). `MIDORISU_SUSFS_4.19.patch` is still compatible with it: the kernel
patch exports everything the driver calls — `susfs_init`,
`susfs_start_sdcard_monitor_fn`, `susfs_parse_priority_app_strings`,
`susfs_parse_sus_path_app_strings`, `susfs_set_priority_uid_filter`,
`susfs_show_variant`, `susfs_set_avc_log_spoofing`, `susfs_add_sus_path_loop`,
`susfs_set_current_proc_no_su/umounted` — and the only call it does not
provide, `susfs_set_batch_sid()`, is defined by the driver itself in
`kernel/selinux/selinux.c`.

The patch carries SUSFS **v2.4.0** (de-inlined). Compare against the 2.x line
that MidoriSU/backslashxx track, not `simonpunk/susfs4ksu`: that repo's
`kernel-4.19` branch stopped at the 1.4.2 era (last commit 2025-02-23).

If a later `xx` commit adds a *new* kernel-side symbol, the build fails with an
undefined `susfs_*` reference — that is the signal to regenerate this patch
from MidoriSU's current kernel sources.

## Re-running the check

```sh
git -C <vendor-kernel> worktree add --detach /tmp/pc LineaTan
git -C /tmp/pc apply --check patches/<file>            # standalone
git -C /tmp/pc apply patches/<a> patches/<b>           # sequence
```

Pristine-tree patches were checked one by one; the `SUSFS_*` variants were
checked on top of the patch they modify, which is the only way they can apply.
