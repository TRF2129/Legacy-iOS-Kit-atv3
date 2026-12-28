# AppleTV3,2 recovery handoff

Updated: 2026-12-28

## Purpose

Continue debugging a stock Apple TV 3rd gen Rev A (AppleTV3,2 / A1469 / j33iap / S5L8947) without losing the distinction between verified facts, static code checks, and hardware results.

**No run so far has independently proved genuine `PWND:` DFU followed by a working SSH ramdisk.** Do not describe the project as fixed or a previous commit as known-good without new hardware evidence.

## Device and hosts

- Device: AppleTV3,2, model `j33iap`, CPID `0x8947`.
- Expected SecureROM identity: `SRTG: iBoot-1458.2` (serial form used by Python: `SRTG:[iBoot-1458.2]`).
- ECID seen in logs: `2746171524599` / `0x0000027f649405f7`.
- Linux test host: bare-metal Intel i7-11800H, Ubuntu 26.04.1 x86_64. Not USB-IP or WSL.
- M1 MacBook: proposed new host, but current branch is **not M1-ready**.
- TV is not jailbroken; no userland SSH/injector path. Exact installed ProductVersion/BuildVersion is unknown. Do not assume `12H1006`; logs used `10B809` images with iBoot-1537.

## Repository state

Workspace: `/home/tfox/Legacy-iOS-Kit`

```text
trf -> https://github.com/TRF2129/Legacy-iOS-Kit-atv3.git
origin -> https://github.com/LukeZGD/Legacy-iOS-Kit.git (do not push here)
```

Current local and `trf/main` commit:

```text
6bbd9aebc28bf1038ae18a9bbac59491f6d957c8
Correct USB ownership and diagnose serial timeouts
```

Verify elsewhere:

```bash
git pull
git rev-parse HEAD
# expected: 6bbd9aebc28bf1038ae18a9bbac59491f6d957c8
sha256sum bin/linux/x86_64/pwnedDFU
# expected: 0a7ab18acd5a56f42664dbc06e0db3529558e774730046ef0be0febd1082497b
```

Recent history:

- `6bbd9ae`: corrected Linux script ownership and added serial diagnostics.
- `5e2d7dc`: reverted flawed script changes from `9fd81b1` because startup cleanup released the lock before `main()` and generic usbmuxd started before Apple TV identification.
- `9fd81b1`: flawed ownership commit; do not restore its script changes.
- `bdcaef3`, `7b411a2`, `06227aa`: earlier native Linux reset/reacquisition changes.

Unrelated untracked drafts deliberately not committed:

```text
bin/patches/build-agent-fixes.sh
bin/patches/gaster-validate-patch-results.patch
bin/patches/pwnedDFU-uaf-error-handling.md
```

Do not run `build-agent-fixes.sh` as-is. This handoff is also uncommitted unless explicitly committed later.

## Verified locally / statically

### Current pushed script (`6bbd9ae`)

Mocked tests and static review passed for:

- Linux single-instance `flock` retained through startup and `main()`.
- Startup temporary cleanup does not release the lock or clear EXIT traps.
- Original usbmuxd service state is recorded before any stop.
- AppleTV3,2 identity is probed before generic usbmuxd startup.
- Generic non-AppleTV startup still occurs in the control test.
- Long-lived usbmuxd/iproxy helpers do not inherit the session lock FD.
- Competing Kit process is rejected during the session.
- Owned helpers stop before final lock release.
- Final independent static review reported no concrete remaining script blockers.

These are not Apple TV hardware results. Locking only coordinates copies using the same lock file; it cannot exclude unrelated root processes or tools.

### Current pushed Linux native binary

- Statically linked Linux x86-64 ELF.
- SHA-256: `0a7ab18acd5a56f42664dbc06e0db3529558e774730046ef0be0febd1082497b`.
- Source patch clean-applies and reproduces tested sources.
- Contains explicit DFU interface-0 claims, reset error handling, serial descriptor diagnostics, and earlier memory fixes.
- Serial helper performs language descriptor then serial descriptor requests, up to three 1000 ms attempts on the same handle.
- Mock tests passed for valid PWND text, transient timeout followed by success, and immediate disconnect.

### Payload

- Native and Python payload constructions match: 676 bytes.
- SHA-256: `30cbad92942a073778b56abe12a27e0b51817550795ac0653f53111e79a8b1e7`.
- Overwrite: 1660 bytes, with `0x34000000` at offset `0x660 + 20`.
- Leak helpers use valid stack buffers; the NULL-buffer suspicion was checked and rejected.

## Not verified / still broken

1. **No verified PWND or SSH ramdisk success.**
2. Latest Linux native attempt:
   - Stage 2 reset succeeded.
   - UaF submit/cancel returned `0` (host acceptance only).
   - Stage 4 overwrite returned `-9` (`LIBUSB_ERROR_PIPE`).
   - Payload returned `-7` (`LIBUSB_ERROR_TIMEOUT`).
   - Final reset returned `-5` (`LIBUSB_ERROR_NOT_FOUND`).
   - Language descriptor repeatedly returned `-7`, then `-4`/no device.
   - No `PWND:` serial appeared.
3. Serial diagnostic proved the **language descriptor** timed out, not the later serial string request. More serial retries are not an exploit fix.
4. Native dispatch originally checked only CPID, not exact SRTG. An exact-SRTG candidate guard was developed but not pushed.
5. Interface claiming differs from PyUSB, but causation for `-9`/`-7` is unproven. Do not change claims, auto-detach, delays, and timeouts together speculatively.
6. `device_send_unpacked_ibss()` still performs `gaster reset` before `irecovery -f pwnediBSS.dfu` for `device_proc == 6`. This can destroy pwned state and affects macOS too.
7. Post-iBSS validation accepts generic `CPID`/`MODE` responses and sets `device_ibss_sent=1`; this is not strong proof of valid pwned boot state.
8. `--pwned-dfu` and `--sshrd-diagnose` can assume/bypass proof. Diagnostic mode is not evidence of success.
9. `10B809` ramdisk images are hardcoded for Apple TV. Newest-firmware compatibility is unestablished. Do not change builds without stage evidence.
10. No usbmon/EP0 A/B trace has identified the first divergent URB.

## Failed theories / claims not to repeat

- `Status: ok` means acquisition completed, not PWND exists.
- Gaster `ret: true` and tool exit code `0` are not proof of pwning.
- `SRTG=N/A` is not proof of pwned iBSS; plain Recovery can report it too.
- Old `newlog10.txt` apparent ramdisk progress followed a false passthrough and repeated `No connected device found`; it was not success.
- `PWND:[gaster]` versus `PWND:[checkm8]` naming is not itself failure.
- Payload bytes and overwrite construction match the reference; do not blame stale payload bytes without new evidence.
- Commit `46b9fb7` said native previously reached ramdisk but explicitly left hardware verification pending. There is no verified known-good native commit to restore.
- Earlier 1 ms UaF delay and 1000 ms overwrite/payload timeout commits (`1f796a5`, `72c0506`) were reverted by `46b9fb7`; they are not proven fixes.
- Do not reintroduce USB-IP/WSL theory for the bare-metal Intel host.

## Unpushed native candidate — do not install as-is

Scratch: `/tmp/ori-1000/ses_x2a8hfrf/thr_48n3tdvg/scratchpad/native-guard-review`

It contains exact SRTG validation, UaF completion logging, and cleanup changes. Reviews found repeated asynchronous ownership problems. Later edits added:

- `usb_get_context()` for the explicit libusb context.
- Submitted-vs-never-submitted transfer state.
- Bounded completion handling and deallocation only after callback.
- Temporary exploit result pointer so `NULL` does not overwrite the global device handle.

Mock tests passed for completed/deferred/missing callbacks, but the candidate has **not** received a clean final review after all edits and is not installed or pushed. Process teardown still needs review when an active transfer cannot be reaped. Do not treat its static hash as approved. The decision was to stop expanding this patch and obtain a controlled Python reference result first.

## M1 MacBook assessment: NO-GO at `6bbd9ae`

- `bin/linux/x86_64/pwnedDFU` is Linux x86-64 and will not run on M1.
- Linux `flock`/exclusive ownership changes are Linux-gated.
- Linux serial diagnostics do not apply to macOS.
- AppleTV3,2 selects `tool="ipwnder"`, but `ipwnder+="$dir/pwnedDFU"`; macOS actually runs **`bin/macos/pwnedDFU -p`**, not `bin/macos/ipwnder -p`.
- `bin/macos/pwnedDFU`, `ipwnder`, `gaster`, `irecovery`, `iproxy`, and `usbmuxd` have x86_64 and arm64 slices. Architecture compatibility does not prove signing, USB behavior, or exploit success.
- Mac binaries are unchanged and untested here.
- Mac path still performs gaster reset before patched iBSS upload.
- Stock macOS lacks GNU `timeout`; unguarded PWND/post-iBSS queries can return empty output and cause false failures. `--sshrd-diagnose` also uses `lsusb`, which stock macOS lacks.
- Existing setup stops `AMPDevicesAgent`, `AMPDeviceDiscoveryAgent`, and `MobileDeviceUpdater`; consider this when interpreting detection failures.
- `clean_startup` is cross-platform but is not an exploit fix.

Do not swap Mac tools immediately before a test without validation. If proceeding experimentally, save the full log and do not infer PWND from exit status alone.

## Next controlled test on Linux

Use clean, confirmed SecureROM DFU. Do not run native and Python simultaneously. Power-cycle/re-enter DFU between attempts.

```bash
cd /path/to/Legacy-iOS-Kit
mkdir -p tmp-ipwndfu-reference
cd tmp-ipwndfu-reference

sudo env \
  PYTHONPATH=../resources/ipwndfu \
  LIBUSB_DEBUG=4 \
  python3 ../resources/ipwndfu/checkm8.py \
  2>&1 | tee ../ipwndfu-reference.log
```

Reference compilation check:

```bash
/usr/bin/python3 -I -m py_compile \
  resources/ipwndfu/checkm8.py \
  resources/ipwndfu/dfu.py \
  resources/ipwndfu/usb/backend/libusb1.py
```

Send the complete `ipwndfu-reference.log`, especially:

- UaF setup and `0x800` data submission/completion;
- cancellation completion and `DFU_CLRSTATUS` (`0x21, 4`);
- overwrite setup/status;
- payload DNLOAD/status;
- final reset and descriptor requests.

Ideal next diagnostic: one controlled A/B EP0 usbmon capture from the same clean `SRTG:[iBoot-1458.2]` state, same port and libusb backend/version:

1. current native path unchanged;
2. repository Python reference unchanged.

Do not alter delays, timeouts, interface claims, or serial retries during comparison. Identify the first divergent URB rather than guessing.

## Independent state check after any attempt

Do not immediately reset or send another boot chain:

```bash
sudo bin/linux/x86_64/irecovery -q
```

Accept only an actual `PWND:` field as evidence. `PWND: checkm8` or `PWND: gaster` can both be valid depending on tool. If no PWND exists, do not claim success or continue blindly.

## Key source locations

- `restore.sh`: tool selection, PWND verification, iBSS helper, ramdisk flow, Linux ownership.
- `resources/ipwndfu/checkm8.py`: reference exploit and payload selection.
- `resources/ipwndfu/dfu.py`: reference acquire/reset/release behavior.
- `resources/ipwndfu/usb/core.py`: lazy interface claiming for class/interface requests.
- `bin/patches/ipwnder32-linux-reconnect.patch`: current pushed Linux native source patch.
- `bin/linux/x86_64/pwnedDFU`: current pushed Linux binary.
- `bin/macos/pwnedDFU`: actual macOS AppleTV3,2 exploit binary, unchanged.

## Operating rules for the next session

1. Preserve the difference between static validation and hardware proof.
2. Do not claim a fix from a clean build or mocked test alone.
3. Do not stack speculative timing/timeout/claim changes.
4. Require exact SecureROM identity before using the hardcoded `0x8947` / iBoot-1458.2 payload.
5. Treat submit/cancel `0` as host acceptance only, not proof UaF reached the device.
6. Do not continue to iBEC/ramdisk without independent PWND evidence.
7. Save complete logs before resets or retries.
8. Ask before committing/pushing; `trf/main` is intended, not `origin`.
