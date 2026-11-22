# Inline backend archived - Tracepoint only (2026-11-22)

## Decision

venus (Xiaomi 11 / sm8350 / kernel 5.4) uses **Tracepoint only** from 2026-11-22 onward:

- CI default `kernel_ref=tracepoint`
- CI default `ksu_ref=v1.7.0`
- Every release is built from the `tracepoint` branch with Tracepoint defconfig

The Inline backend (`CONFIG_KSU_HOOK_SUSFS_INLINE=y`) is archived as experiments only.

## Branches

| branch | head | note | status |
|---|---|---|---|
| `tracepoint` | `a0c72293` | run43 baseline, `CONFIG_KSU_HOOK_TRACEPOINT=y` | **supported** |
| `inline-hooks` | `1c9bda19` | manual 12 direct-call sites | archived (run42/45 bootloop) |
| `fix/inline-su-swap` | `ff071212` | collaborator: `copy_to_user` rewrite su -> sh in faccessat/statx | archived (merged to main) |
| `fix/inline-su-early` | `296bf22` | sucompat moved before `susfs_is_current_proc_umounted()` + armed anchor | archived (never device-tested) |

`main` now contains all Inline experiment code (merge `deb10daf`) for reference only.

## Why Inline was dropped

1. `do_execveat_common()` calls `susfs_is_current_proc_umounted()` before sucompat and jumps to `orig_flow`; app-domain processes are almost always umounted, so the exec direct-call never runs.
2. SUSFS masks `/system/bin/su` as `/system/bin/sh` (same inode); `su -c id` in Termux returns the original uid (u0_a314); dmesg shows only `sucompat hit (stat/faccessat)` and never `direct exec su -> ksud`.
3. Issue #8 records uid 0/2000 producing no hit at all - same root cause.
4. Tracepoint was proven stable on run43 / ak3-susfs-7.

## Rollback / reference

- Safest rollback: `ak3-susfs-7` (run43, Tracepoint + FinaSU v1.6.1)
- Latest release: `ak3-susfs-10` (run60, Tracepoint + FinaSU v1.6.4)
- Rebuild: dispatch `build-susfs.yml` with defaults (`kernel_ref=tracepoint`)

## Kept CI steps

`Patch FinaSU Inline sucompat (...)` and `SUSFS Inline direct-entry gate` both check
`CONFIG_KSU_HOOK_SUSFS_INLINE=y` in `venus_defconfig` first, so they self-skip on
Tracepoint builds. No need to delete them.
