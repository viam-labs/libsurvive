# Device Pairing in libsurvive

A systematic analysis of how libsurvive discovers, identifies, configures, and pairs
SteamVR/Vive hardware. All file/line references are against the tree as of the time
of writing.

## 1. Terminology

"Pairing" in libsurvive overlaps two distinct concepts that are easy to confuse:

| Concept | What it really is | Where it lives |
|---|---|---|
| **USB enumeration / device discovery** | Walking the USB bus, matching VID:PID against `KnownDeviceTypes[]`, creating a `SurviveObject` for each match, and reading its config blob. This is what happens on every startup for wired devices and for already-paired wireless dongles. | `src/driver_vive.c`, `src/driver_vive.config.h` |
| **Wireless controller pairing** (`pair-device`) | A one-time-per-device handshake initiated by sending feature report `0xAD` (`VIVE_COMMAND_PAIR`) to a Watchman/Knuckles dongle. The dongle firmware then listens for a controller to be powered on in pairing mode and binds the two. libsurvive sends the trigger only; the dongle does the actual binding. | `src/driver_vive.c:1020-1027` |

Most user-visible "pairing" problems are actually enumeration or config-load problems.
The two paths are described separately below.

## 2. The two entry points

```
survive_init()                            (public API — survive_api.c / survive.c)
   └─ survive_init_internal()             survive.c:346-567   loads config.json, env vars
        └─ ... returns ctx in STOPPED state

survive_startup(ctx)                      survive.c:642-767   loads drivers
   └─ DriverRegHTCVive(ctx)               driver_vive.c:3278  the main USB driver
        ├─ sv->requestPairing = survive_configi(ctx, "pair-device", ...)   line 3282
        ├─ survive_usb_init(sv)                                            line 3290
        │    ├─ survive_usb_subsystem_init()  → libusb_init / hid_init
        │    └─ setup_hotplug()  or  survive_get_usb_devices() + loop
        │         └─ survive_vive_add_usb_device(sv, dev)   line 754
        └─ optional DriverRegGatt for BLE base stations    line 3297
```

The HTCVive driver is registered at link time (`REGISTER_LINKTIME(DriverRegHTCVive)`,
line 3339) and is auto-loaded by `survive_startup` if no other driver was requested
on the command line.

## 3. Device identification

`KnownDeviceTypes[]` (`driver_vive.c:268-343`) is a flat table of VID/PID -> device
template. Each entry carries:

- `vid`, `pid` — match key
- `type` — internal enum (`USB_DEV_HMD`, `USB_DEV_HMD_IMU_LH`, `USB_DEV_WATCHMAN1`,
  `USB_DEV_TRACKER0`, `USB_DEV_TRACKER1`, `USB_DEV_W_WATCHMAN1`)
- `name` — human label (shown in logs)
- `codename` — short tag used in tracking output (`HMD`, `WM0`, `KN0`, `TR0`, `T20`,
  `WW0`, `BRD`). The third character is auto-incremented on collision (so two
  trackers become `TR0` and `TR1`).
- `endpoints[]` — USB endpoint numbers and the data-callback interface to attach
- `magics[]` — initialization byte sequences (sent as feature reports during the
  MAGICS state) plus a power-off counterpart

The supported devices today are:

| VID    | PID    | Type            | Codename | Notes |
|--------|--------|-----------------|----------|-------|
| 0x0bb4 | 0x2c87 | HMD mainboard   | BRD      | HTC vendor ID |
| 0x0bb4 | 0x030e | HMD mainboard pro | BRD    | |
| 0x28de | 0x2000 | HMD IMU + LH    | HMD      | |
| 0x28de | 0x2101 | Watchman dongle | WM0      | Wireless; **pair-able** |
| 0x28de | 0x2102 | Knuckles dongle | KN0      | Wireless; **pair-able** |
| 0x28de | 0x2022 | Tracker (gen1)  | TR0      | Wired |
| 0x28de | 0x2300 | Tracker (2018)  | T20      | Wired |
| 0x28de | 0x2012 | Wired Watchman  | WW0      | Wired |

`find_known_device()` (`driver_vive.c:739`) does the lookup. Unknown VID/PID combos
are logged at verbose level 110 and silently skipped (line 767).

## 4. Discovery and config-load flow

For each USB device the bus walker returns,
`survive_vive_add_usb_device()` (`driver_vive.c:754-838`) does the following:

1. Read VID/PID (`survive_get_ids`). Failure -> `SV_WARN("Could not get vid:pid...")`.
2. Look up in `KnownDeviceTypes[]`. Miss -> log + return.
3. Allocate a `SurviveUSBInfo`, slot it into `sv->udev[]`, open the USB handle
   (`survive_open_usb_device`). Failure -> roll back and return.
4. HMD-specific guard rails: at most one mainboard, at most one HMD IMU; the second
   triggers `SV_WARN("Multiple HMDs are not supported currently.")` at line 794.
5. Under HIDAPI, immediately call `survive_create_device()` and `survive_add_object()`
   so the object exists before any USB traffic. Under libusb, the object is created
   lazily inside the config state machine.
6. Kick off the config state machine: `survive_start_get_config(sv, usbInfo, 0)`
   (definition near `driver_vive.c:930`).

The state machine in `driver_vive.config.h` walks each device through:

```
MAGICS         setup_magic()         driver_vive.config.h:33-47
   │           Iterates magics[] from KnownDeviceTypes, sends each via
   │           VIVE_REPORT_COMMAND feature report, expects ack with same length.
   ▼
CONFIG         setup_config_req()    driver_vive.config.h:20-23
   │           1. Sends VIVE_REPORT_CONFIG_READMODE; device replies with
   │              expected length in bytes 1-2 of the response.
   │           2. Loops sending VIVE_REPORT_CONFIG_READ; device streams the
   │              compressed JSON in <=63-byte chunks until size == 0.
   │           3. survive_simple_inflate() (survive.c:1150-1196) inflates
   │              the deflate stream into so->conf (up to 64 KiB).
   ▼
VERSION        setup_version()       driver_vive.config.h:24-27
   │           parse_tracker_version_info() parses the firmware/hw strings,
   │           then SURVIVE_INVOKE_HOOK_SO(config, ...) fires user callbacks
   │           with the JSON blob (line 223).
   ▼
IMU_SCALES     setup_config_imu_scales()  driver_vive.config.h:28-31
   │           Reads gyro/acc scale modes, calls
   │           survive_default_set_imu_scale_modes().
   ▼
DONE           cleanup: at line 264 the per-endpoint interfaces from
               KnownDeviceTypes are attached so real data callbacks start.
```

`survive_config_poll()` (`driver_vive.config.h:289-313`) is what actually pumps
the state machine and is invoked from the main `survive_vive_usb_poll()` loop
(`driver_vive.c:1029`).

The decompressed JSON (typically ~50 KiB) lives at `so->conf`/`so->conf_cnt` and
contains the device's sensor geometry, IMU bias and lighthouse calibration cache
required for tracking. Without it the object is registered but useless.

## 5. The wireless pairing path

This is the only path that actually says "pair":

```c
// driver_vive.c:1020-1027
if ((usbInfo->device_info->pid == 0x2102 || usbInfo->device_info->pid == 0x2101)
    && usbInfo->so == 0
    && sv->requestPairing
    && (sv->lastPairTime + 1) < now
    && now > 3) {
    update_feature_report(usbInfo->handle, 0,
                          vive_request_pairing, sizeof(vive_request_pairing));
    SV_VERBOSE(10, "Pairing attempt...");
    sv->lastPairTime = now;
}
```

The packet itself (`driver_vive.c:238`):

```c
static uint8_t vive_request_pairing[] = {
    VIVE_REPORT_COMMAND,   // 0x04
    VIVE_COMMAND_PAIR,     // 0xAD
    0x03, 0x01, 0x10, 0x27 // 3-byte payload, timeout=0x2710 (10000 ms?)
};
```

Important properties of this path:

- It is **driven entirely by the dongle**. libsurvive does not negotiate with the
  controller. Sending `0xAD` puts the dongle in "listening" mode; the controller
  must be powered on in pairing mode (system button held) for the dongle firmware
  to capture it.
- It fires **once per second** until the dongle has bound something (gated by
  `usbInfo->so == 0`). Once libsurvive sees a controller behind that dongle and
  creates a `SurviveObject`, the loop stops.
- It requires `pair-device` (`STATIC_CONFIG_ITEM` at `driver_vive.c:873`) to be set
  to truthy. The default is **0**, so out of the box no pairing packet is ever sent.
- The 3-second wall-clock guard (`now > 3`) avoids races during initial enumeration.

Recently paired controllers persist on the dongle across power cycles, so for most
users pairing is a one-shot operation. After that the dongle simply enumerates and
its USB endpoint relays the controller's data on every run.

## 6. Configuration knobs that affect pairing/discovery

| Config key | Type | Default | Effect |
|---|---|---|---|
| `pair-device` | bool | 0 | Enable the `0xAD` pairing loop in `survive_vive_usb_poll`. Required to bind a new wireless controller. |
| `blacklist-devs` | string | `""` | Comma-separated codenames to refuse. Checked in `survive_create_device` (`survive_default_devices.c:30-33`). Useful for ignoring a tracker you don't want to start. |
| `gatt` | bool | (unset = on) | Loads the BLE GATT driver for base-station control. Disabling skips lighthouse wake/sleep over BLE. |
| `configfile` | string | `config.json` | The cached per-rig JSON. Contains lighthouse positions and disambiguator state; missing/stale files force re-calibration. |
| `force-calibrate` | bool | 0 | Throw away cached lighthouse positions and re-solve. |
| `disable-calibrate` | bool | 0 | Refuse to re-solve even if the cache is missing. |
| `force-ootx` | bool | 0 | Re-read OOTX from lighthouses (regenerates LH calibration cache). |
| `lighthousecount` | int | 0 | Expected lighthouse count. Discovery code uses this to size `ctx->bsd[]`. |
| `lighthouse-gen` | int | 0 (auto) | Force LH protocol gen 1 or 2; useful if disambiguator mis-detects. |
| `v` / `--v` | int | 0 | Verbosity. Most pairing-relevant messages need `-v 10` or `-v 100`. |
| `usbmon-record` / `usbmon-playback` | string | unset | Record/replay raw USB capture for debugging unsupported hardware. |

Any of these may also be set via environment variables prefixed with `SURVIVE_`, e.g.
`SURVIVE_PAIR_DEVICE=1` or `SURVIVE_BLACKLIST_DEVS=TR0,WM0`.

## 7. Failure modes (what the user actually sees)

### Discovery-level failures

| Symptom / log line | Meaning | Cause |
|---|---|---|
| `usb fault N (...)` then `SURVIVE_ERROR_HARDWARE_FAULT` | `libusb_init`/`hid_init` failed. | Missing libusb permissions (no udev rule), driver locked by another process (SteamVR), no `usbmon` on usbmon driver. |
| `Couldn't get list of USB devices` | `libusb_get_device_list` failed. | libusb permission/version mismatch. |
| `No USB devices detected` (info) then `-1` from `DriverRegHTCVive` | Walked the bus, found zero matches. | Device unplugged, driver bound to OS class driver, VID/PID not in `KnownDeviceTypes[]`. |
| `USB device 28de:NNNN in an unknown type; ignoring` (verbose 110) | VID/PID didn't match the table. | New hardware revision, third-party tracker. (Note: format string has a typo, `%x4x`, so the PID prints oddly.) |
| `Could not get vid:pid for usb device.` | `libusb_get_device_descriptor` returned an error before identification. | Device disconnected mid-enumeration, transient libusb issue. |
| `Multiple HMDs are not supported currently.` | Second HMD enumerated. | Multiple HMDs plugged in. The second is rejected without freeing its `SurviveUSBInfo` (see §8). |

### Per-device init failures

| Symptom / log line | Meaning | Cause |
|---|---|---|
| `Waiting, Transfer status N at T sec for X (R)` (verbose 110) | A feature-report transfer stalled or timed out; backed off and retried (+20 ms, then +1 s after 5 stalls). | Cold device, USB hub issue, controller asleep. Usually self-resolves. |
| `Transfer status N at T sec for X` (warn) | Non-STALL/non-TIMEOUT transfer failure -> bail out of state machine. | Device disconnected, kernel detach, hub reset. |
| `Magic for X was not acked; length A vs B` | Device returned fewer bytes than the magic we sent. | Wrong magic for that PID; resubmits. |
| `Config request failed; trying again T X (A > B)` | Streamed config bytes < advertised length. | Transfer truncation, device confusion; retries from scratch. |
| `Invalid config for X` (`SURVIVE_ERROR_INVALID_CONFIG`) | `survive_simple_inflate` failed and wrote the raw stream to `libz_error.stream` (with zlib) or returned a puff error code. | Corrupt JSON on device, mid-stream disconnect, decompressor mismatch. **Fatal for that device.** |
| `Unknown config command 0x..` (`SURVIVE_ERROR_GENERAL`) | Device replied to a config read with an unrecognized report id. | Firmware version skew. |
| `Config state machine saw packet of type ... at state ...; not sure how to proceed.` | Out-of-band reply, state machine confused. | Concurrent SteamVR access, dropped transfer. |

### Wireless-pairing-specific symptoms

These do not produce explicit error logs — the failure mode is "nothing happens".
With `-v 10` you will see `Pairing attempt...` once per second; if you never see
a subsequent `Adding tracked object KN0 from HTC` for the controller, pairing did
not complete. Possible reasons:

- `pair-device` was not set, so no `0xAD` was sent.
- The controller is not actually in pairing mode (system button held until LED
  blinks blue), or its battery is too low.
- Another host (SteamVR on the same machine, lighthouse-runtime service) already
  owns the dongle.
- The dongle has a different binding already and the controller you are powering
  on is bound to a different dongle.

## 8. Known weaknesses / areas for improvement

These are real issues spotted while reading the code; each is a candidate for a
follow-up PR.

1. **`survive_create_device` codename collision uses `sizeof(driver_name)`**
   (`survive_default_devices.c:43`): the `memcmp` length is `sizeof(driver_name)`,
   which is `sizeof(const char *)` = 8 on 64-bit. The intent is clearly to compare
   the 3-character codename. The bug accidentally works because codenames are short
   and stored in a zero-padded buffer, but it makes the dedupe matching fragile and
   over-broad. Should be `strlen(device_name)` or a fixed 3.

2. **Codename collision bumps `codename[2]`**: after `'9'` (`0x39`) you get `':'`,
   `';'`, etc. Anyone running 10+ trackers will get ASCII garbage in logs and the
   `device->codename[2]++` loop has no upper bound. Codenames should be base-36 or
   bounded by `MAX_USB_DEVS`.

3. **Format string bug in unknown-device log** (`driver_vive.c:767`):
   `"USB device %04x:%x4x in an unknown type; ignoring"` — the second specifier is
   `%x4x` which `printf` interprets as `%x` followed by literal `4x`. PIDs render
   wrong, making this log nearly useless when reporting unknown hardware.

4. **Second-HMD path leaks `usbInfo`** (`driver_vive.c:792-796`): unlike the
   mainboard path (line 786) which decrements `udev_cnt` and frees the slot, the
   IMU/LH branch does `return -4` while leaving the new `usbInfo` in
   `sv->udev[udev_cnt-1]` with its USB handle open. Reproducing this requires two
   HMDs but the bug will manifest as a stuck USB handle and a phantom device entry.

5. **No retry budget on config load**: `Magic ... not acked`, transfer stalls and
   `Config request failed; trying again` all retry forever. A misbehaving device
   can keep `survive_vive_usb_poll` busy indefinitely with no escalation. Adding a
   "give up after N retries with an explicit error" path would make troubleshooting
   easier.

6. **`pair-device` is global, not per-dongle**: when set, every Watchman/Knuckles
   dongle without an object gets a pairing packet every second. If you have two
   dongles and only want to pair one, libsurvive will try to pair both. A per-dongle
   pairing flag (or a `pair-dongle=WM0`-style targeting) would be safer.

7. **`Pairing attempt...` is at verbose 10 only**: there is no INFO-level breadcrumb
   that pairing was attempted, and no message when pairing succeeds. The user just
   sees the controller appear (`Adding tracked object KN0 ...`) with no causal
   link. A single `SV_INFO("Pairing %s succeeded", ...)` at the moment `usbInfo->so`
   first becomes non-null after a pairing attempt would dramatically improve UX.

8. **No mechanism to forget/unbind a controller from a dongle from libsurvive**:
   binding is sticky in the dongle firmware; libsurvive offers no command for the
   reverse operation. Users have to use SteamVR or a vendor tool.

9. **`blacklist-devs` matches against pre-collision codename**
   (`survive_default_devices.c`): the check happens before codenames are deduped
   in the loop at lines 42-47, so blacklisting `TR1` works for the second tracker
   only if it has already collided. The semantics are confusing; the field would
   benefit from clearer documentation or matching on PID/serial.

10. **Hotplug is libusb-only** (`driver_vive.libusb.h`, `driver_vive.hidapi.h:184`):
    the HIDAPI backend never picks up newly-plugged devices, only what was present
    at `survive_usb_init`. On Windows (the typical HIDAPI build) this means users
    must restart libsurvive after plugging in any device.

11. **Decompression buffer is a fixed 64 KiB stack array** (`driver_vive.config.h:198`):
    `uint8_t uncompressed_data[65536]` on the stack. A device whose JSON inflates
    past 64 KiB will silently truncate. The size has not bit anyone yet but the
    failure mode is silent corruption.

## 9. Troubleshooting playbook

When a device "won't pair" or "won't show up", run through these in order.

### Step 1 — confirm libsurvive can see the dongle/device at all

```
survive-cli --v 10
```

Look for `Enumerating USB device 28de:21NN <Name>`. If you do not see your device:

- Is it powered? (Wireless dongles need to be in a powered USB port; some draw
  more than a bus-powered hub provides.)
- On Linux, check `lsusb` for the expected VID/PID.
- On Linux, check that your user has access to the device. The libusb open will
  fail silently otherwise. A typical udev rule:
  `SUBSYSTEM=="usb", ATTRS{idVendor}=="28de", MODE="0666"`.
- Is SteamVR / `vrserver` / `lighthouse-runtime` running? It will hold an exclusive
  claim. Stop it before running libsurvive.
- If you see `usb fault` errors, libusb itself can't init. Reinstall libusb-1.0
  or check `ldd` on the binary.
- If `lsusb` shows the device but libsurvive doesn't, you may be hitting the
  unknown-VID/PID path. Re-run with `--v 110` to see
  `USB device ...:... in an unknown type; ignoring`.

### Step 2 — confirm config blob loaded

```
survive-cli --v 100
```

You should see, for each device:

```
Submitting magic <name> at T sec for <codename> - <name> (length N)
Magics done in T sec for <codename> <name>
Config readmode in T sec for <codename> expected length: NNNNN
Config done in T sec for <codename>, len NNNNN
Version done in T sec for <codename>
```

If you see `Invalid config for <codename>`, the JSON failed to inflate. With zlib
enabled, libsurvive writes the raw compressed stream to `libz_error.stream` in
the working directory; inspect that file. With the puff backend, you'll get
`puff returned error code N`. In either case the device firmware blob is suspect
— try power-cycling the device, and if it persists, capture a `--usbmon-record`
session and file an issue.

If you see repeated `Config request failed; trying again ...`, the device is
returning truncated data. This usually clears after a power cycle of the dongle
or after stopping any other USB consumer.

### Step 3 — for wireless: confirm the pairing trigger is firing

```
survive-cli --v 10 --pair-device
```

You should see `Pairing attempt...` lines once per second after the 3-second
startup grace period. If you do **not**:

- Confirm `--pair-device` was actually parsed. Some shells (Windows PowerShell)
  rewrite `--`; try `SURVIVE_PAIR_DEVICE=1` instead.
- Confirm `sv->requestPairing` is set by re-checking that the dongle
  (`28de:2101` or `28de:2102`) was enumerated in step 1. The loop is gated on
  the dongle being in `sv->udev[]`.

Once `Pairing attempt...` is firing, put the controller into pairing mode (system
button held until the LED blinks blue, ~5 seconds). Within ~10 seconds you should
see:

```
Adding tracked object KN0 from HTC
Submitting magic ... for KN0 ...
... Config done ... for KN0 ...
```

If you see `Pairing attempt...` indefinitely without `Adding tracked object`:

- Battery: low-charge controllers will not pair. Charge over USB and retry.
- Conflicting binding: a controller previously paired to a different dongle may
  refuse to bind. Some controllers can be force-reset by holding system + trigger
  + grip during power-on, then retry.
- Dongle conflict: if multiple dongles see the pairing broadcast, the controller
  may bind to the wrong one. Temporarily unplug others or use `blacklist-devs`
  to ignore them while pairing.

### Step 4 — capture a USB trace for the libsurvive maintainers

```
sudo modprobe usbmon
sudo setfacl -m u:$USER:r /dev/usbmon*
survive-cli --usbmon-record pair-attempt.pcap.gz --htcvive --pair-device --v 100
```

Note that the companion `pair-attempt.pcap.gz.usbdevs` file is required for the
trace to be analyzable — both files should be shared together.

### Step 5 — common environment-level gotchas

- **SteamVR is running**: stop it. SteamVR claims wired and wireless devices
  exclusively on most platforms.
- **udev rules missing**: until they exist, only root can talk to the USB
  endpoints. `sudo survive-cli ...` proves this; the fix is the udev rule above.
- **HIDAPI build, no hotplug**: plugging in a device after startup is invisible.
  Restart libsurvive.
- **Stale `config.json`**: if you re-paired a controller to a different dongle,
  cached lighthouse data is fine but per-device entries can drift. Run with
  `--force-calibrate` if poses come up immediately wrong.
- **Two libsurvive processes**: only one libusb consumer can claim a device's
  interfaces at a time. Check for a stray `survive-cli` or test binary.

## 10. Cheat sheet — files to read in order

1. `src/driver_vive.c:268-343` — what devices we know about.
2. `src/driver_vive.c:754-838` — what happens when each device appears.
3. `src/driver_vive.c:1017-1034` — the pairing loop and config pumping.
4. `src/driver_vive.config.h:50-287` — the MAGICS -> CONFIG -> VERSION ->
   IMU_SCALES -> DONE state machine.
5. `src/survive.c:1150-1196` — config decompression.
6. `src/survive_default_devices.c:28-77` — `SurviveObject` allocation, blacklist
   handling, codename collision logic.
7. `src/survive.c:642-767` — top-level driver loading.

Together these seven blocks contain essentially the entire device-pairing surface
area of libsurvive.
