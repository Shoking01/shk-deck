# Runbook — the deck stops rendering (recurring)

**Applies to:** Redragon StreamCraft SS550 v3 (`0200:3000`).
**Symptom family:** keys backlit but every LCD black, and no host can paint —
neither our driver nor the vendor app.

This failure has been observed more than once. Follow the runbook in order; do
not improvise writes at the device.

> ## The two rules that explain everything
>
> ### Rule 1 — the deck re-enumerates itself ~1–3 s after power-up
>
> It is **not** a fixed "2.3 s writable window". The deck boots in two stages:
> it appears on the bus, then leaves it, then comes back. Measured with
> **zero host writes** (`quiet_probe`, only `GET_REPORT` reads in between):
>
> | t after power-up | state |
> |---|---|
> | `+ 1000 ms` | present, control reads answer |
> | `+ 2063 ms` | present, control reads answer |
> | `+ 3126 ms` | **leaves the USB bus** |
> | `+ 7366 ms` | still absent |
> | `+ 8426 ms` | **back on the bus** |
>
> A second run left at `+953 ms` and returned at `+4781 ms` (absent 3.8 s), so
> the departure point varies between roughly 1 s and 3 s and the absence lasts
> 4–5 s.
>
> **There is more than one re-enumeration.** A later run showed the deck come
> back at `+1859 ms` (absent only 828 ms), a fresh handle accept `HAN`, and then
> the device vanish again **502 ms later** with `0x48F`. That "return" was an
> intermediate appearance, not the final one. So the boot sequence is: appear →
> leave → briefer appearance → leave → settle.
>
> **The only safe rule: wait until the deck has been continuously present for a
> few seconds before opening a handle.** Opening at the first or the second
> appearance yields a handle that dies with `0x48F` moments later. Checking
> presence continuously for 3 s costs nothing and covers every observed
> transition.
>
> **Any handle opened before the deck settles is dead forever.** It is a handle
> to a device instance that no longer exists, which is exactly what
> `0x48F` (`ERROR_DEVICE_NOT_CONNECTED`) and `0x3E5` (`Overlapped I/O operation
> is in progress`) mean here. Re-opening during the same boot does not help —
> measured three times in `reopen_probe`:
>
> ```text
> t=+ 3009ms  ERR 0x1F
> t=+ 4073ms  reopened after 62ms
> t=+ 5086ms  write after reopen ERR 0x3E5
> ```
>
> ### Rule 2 — the first stage *is* writable; everything after it is still being measured
>
> The hardware gate painted bottom-left WHITE and top-right RED at `t=+68 ms`,
> inside stage 1. That is real and still the gate.
>
> An earlier run reported, after the reboot, `HAN` accepted, `BAT` accepted,
> image chunk accepted, then **`STP` refused with `0x1F`**. That run opened its
> "fresh" handle at the **first** reappearance, which is now known to be an
> intermediate appearance — so that `STP` result is not trustworthy either and
> is being re-measured with a handle opened only after the deck settles.
>
> Do **not** change the driver on the strength of the old `STP` result. Wait for
> the stable-presence run.
>
> ### What this changes about diagnosis
>
> - A human-timed command is too late: it always lands during the reboot, when
>   the device is gone or its old handle is stale.
> - Diagnosis must **start the tool first and replug second**, and the tool must
>   wait for the **second** appearance, not the first:
>
>   ```powershell
>   cargo run -p ss550-driver --example hardware_gate -- --wait-hotplug
>   ```
>
> - "It is connected" proves nothing. Control transfers answer during stage 1,
>   during the absence the device is simply gone, and after the reboot the
>   static identity report answers again whether or not writes work.
>
> Why the firmware reboots on power-up is **not** established. See §5.

---

## 1. Confirm the state in ~30 seconds

```powershell
cd crates
cargo run -p ss550-probe --example test_write_path
```

Read the **first** line only. It is the whole diagnosis:

| Output | Meaning | Action |
|---|---|---|
| `DIS ok bytes=1025 elapsed=0ms` | endpoint healthy | go to §4 (render) |
| `DIS ERR elapsed=1005ms ... 0xE5` | stale handle, or a transfer that never completes | §3 recovery |
| `DIS ERR elapsed=0ms ... 0x1F` (`ERROR_GEN_FAILURE`) | **three** possible causes — see below | §3 recovery |
| `ERR ... 0x48F` (`ERROR_DEVICE_NOT_CONNECTED`) | the handle refers to a device instance that no longer exists (normal during the boot re-enumeration) | §3 recovery |

`0x1F` at **0 ms** is an immediate refusal, and it is *not* the same failure as
`0xE5` at ~1000 ms. Check which one you are looking at before concluding
anything:

- the handle is stale — it was opened before the deck's boot re-enumeration, and
  the device it pointed at is gone (see the top of this file, Rule 1);
- the deck is mid-reboot: it is simply not on the bus, and no handle can reach
  it;
- the report itself was refused by a live firmware.

If it happens on a device you just plugged in, settle first and retry once:

```powershell
cargo run -p ss550-probe --example idle_halt_probe -- --settle 15
```

To rule out the *other* explanation for an instant `0x1F` — opening the wrong
collection — dump the enumeration:

```powershell
cargo run -p ss550-probe --example enumerate
```

It must show `chosen: interface=0 usage_page=0xffa0 vendor_collection=true`. If
`vendor_collection=false`, a write there has no interrupt OUT endpoint and its
instant `0x1F` says nothing about the deck's state.

A value of ~1005 ms is not "slow": it is `hidapi`'s hardcoded 1000 ms ceiling
expiring (`windows_native/mod.rs`, `get_result(&handle, Some(1000))`). There is
no setter for it in `hidapi` 2.6.7.

A 10 s hand-rolled `WriteFile` (`examples/raw_write.rs`) is the way to prove it
is not a timeout problem: it reports `completed=0` and `WaitForSingleObject=258`.

### 1.1 When the deck is not on the bus at all

A second state exists that looks like the first from the app and is not: the
deck **leaves the bus and does not come back**. The app reports
`Device not found with VID 0x0200 PID 0x3000` on every attempt, for as long as
it is left running, and no probe that filters on `VID_0200` can see anything.

Measured on 2026-11-24 (local time; the app log is UTC):

```text
19:16:46  connected: 15 keys - 5 columns - 112x112 images
19:52:46  disconnected: hid_read_timeout/GetOverlappedResult 0x48F
          -> then "Device not found" every attempt for 61 minutes
20:53:1x  reappears; the settle window is interrupted inside 10 s (one flicker)
20:54:07  the app reconnects on its own
```

What distinguishes it from the failures above:

| Check | This state | The halted-endpoint state |
|---|---|---|
| `Get-PnpDevice -PresentOnly` for `VID_0200` | **zero nodes** | present and `OK` |
| `USB\VID_0000&PID_0002` (Code 43, §5.0) | **absent** | may be present |
| `test_write_path` | cannot open anything | `0x1F` or `0xE5` |
| Absence | tens of minutes | 4-5 s (§5.1) |

So: no electrical enumeration at all, not a halted endpoint and not a stale
handle. A device whose endpoint is halted still enumerates. **Nothing
auto-recovers this** — the app retried for 61 minutes without success.

> **Why it matters less than it looks.** This is the *hard* state of a softer
> failure: an app that never feeds the deck lets it reset itself every few
> minutes (§5.2), and one of those resets can leave the firmware off the bus
> instead of re-enumerating. Before you power cycle, check the log for
> `heartbeat: N writes`: a session that never wrote one is the cause, not the
> victim, and the fix is in §5.2 rather than in the USB cable.

The only recovery that has worked is the §3 cycle: unplug at the deck end for a
full 60 s, reconnect on a different port. After it, `hardware_gate` (no
`--wait-hotplug`; the deck is settled by then) must print `connected`,
`initialized (DIS)` and both painted keys. If it does, the transport is healthy
and the app reconnects within one backoff period.

Two things worth knowing before you conclude anything:

- **A reappearance inside the settle window is not a recovery.** The gate exited
  `DeviceNotFound` with `--wait-hotplug` on this episode because the deck
  appeared and was interrupted before the 3 s window closed. That is the settle
  rule working, not a probe bug.
- **The first appearance after the replug is still a boot stage.** Do not
  measure with a hand-run probe; let `--wait-hotplug` watch, or let the app's
  own retry catch the settled device.

### 1.2 When the deck is back but the keys stay black

A third state looks like a dead deck and is not: the app **connects**, the log
counts heartbeats (`heartbeat: N writes in the last 300s`), and a gate probe
paints in `0 ms` — yet every key on the glass stays black.

Measured on 2026-11-25 (09:19 local): the active profile named pictures the
library no longer held (`002-ARROWS_direction-back.jpg`,
`002-ARROWS_direction-forward.jpg`, the Spotify page), and key 1 — the first
key the paint loop touches — failed to read its file. The loop aborted on the
first picture failure, so **no key was painted at all**, and the connect note
then replaced the error, leaving the status line saying only
`Connected — profile 'Gaming' active.` The heartbeat log told the truth: pure
`DIS` writes (135-136 per 300 s), no image bursts.

Both halves are fixed (`crates/ss550-gui/src/main.rs`, `paint_page`):

- a picture the library no longer holds is a **per-key miss**, recorded and
  skipped; the page paints every other key, and only a session failure stops
  it;
- the connect, profile-switch and page notes **join** the miss list instead of
  replacing it, so the status line reads
  `Connected — profile 'Gaming' active. Could not be painted: key 1: the
  library holds no asset named "002-ARROWS_direction-back.jpg"…`.

Diagnosis order for this state: read the log for `heartbeat: N writes` (the
link is alive), run `hardware_gate` (the transport is alive), then read the
status line — it names the keys and the files. Re-import the named pictures
from the key's PICTURE picker, or clear them from the profile.

---

## 2. Rule out the cheap traps first

1. **Do not trust `get_input_report` as proof of anything.** With **zero**
   writes sent, `MI_00` already returns `.V3.SS_550.01.002.`. It is a static
   identity report. Reproduce with:

   ```powershell
   cargo run -p ss550-probe --example probe_control
   ```

   If `baseline-1` and `baseline-2` show the version string, every "VER works"
   conclusion is void.
2. **Do not expect touching the deck to help.** The touch toggle is the
   firmware's own backlight switch. It does not re-initialize the HID endpoint,
   so it cannot recover a stalled transport.
3. **Do not blame USB selective suspend.** It is the first theory that fits
   ("works right after plug-in, dead later"), and it is wrong: a suspended device
   is revived by a control transfer, and `GET_REPORT` keeps working while every
   interrupt OUT write fails. Measured with 5 control transfers interleaved
   between failed writes — all 5 reads returned the identity string, all writes
   stayed dead:

   ```powershell
   cargo run -p ss550-probe --example resume_probe
   ```

   `RESULT: ... a halted endpoint, not a suspended device`.
4. **Do not assume we opened the wrong collection either.** `enumerate` prints
   the chosen collection; it must be `interface=0 usage_page=0xffa0`. An instant
   `0x1F` on MI_01 means "no OUT endpoint here", not "deck is dead".
5. **Do not chase the connect handshake.** `ss550-protocol` distinguishes
   `build_han_bare()` (bare `HAN`, the vendor's `sendHandshakePack`) from
   `build_sleep()` (`CRT|HAN`, sleep). Sending the bare handshake as the very
   first report does **not** keep the endpoint open:

   ```powershell
   cargo run -p ss550-probe --example handshake_probe
   ```

   `RESULT: HAN did not hold the window; it closed at 3011ms.`
6. **Do not chase a keep-alive.** `CRT|CONNECT` sent every 300 ms closed at
   `1203 ms`, and `DIS` every 500 ms closed at roughly the same stage. There is
   no report that extends stage 1, because stage 1 ends with a deliberate
   re-enumeration, not with a timeout.
7. **Do not blame an unread interrupt IN endpoint.** The classic "firmware blocks
   writing status to IN, so OUT stops being serviced" mechanism does not apply:
   a reader thread draining IN continuously changed nothing, and it read **zero**
   bytes for the whole run — this firmware never pushes anything on IN.

   ```powershell
   cargo run -p ss550-probe --example read_in_probe
   ```
8. **Do not try to heal it by reopening the handle.** `reopen_probe` re-opened
   three times, 62 ms each, and every write after a reopen failed. During the
   reboot there is no handle to open; after it, the old one is simply gone.

---

## 3. Recovery (cheapest first)

1. **Close every host that holds the device.** `Stream Station` and its helper
   `streamdockSwitchAudio`. A vendor app that crashes mid-upload is the most
   likely original trigger. Confirm none remain:

   ```powershell
   Get-Process | Where-Object { $_.ProcessName -match 'stream|redragon|hotspot' }
   ```

2. **Full power cycle: unplug the USB for 60 seconds, then reconnect on a
   different port.** A 5 s replug is **not** enough — it has already failed
   where 60 s worked.

   **Verify the cycle actually happened before re-testing.** Painted button
   images do **not** survive a real power loss: after a genuine cycle the deck
   boots blank. So:

   > If a key you painted earlier is **still painted**, the deck never lost
   > power. The USB link was re-enumerated but the firmware kept running with a
   > halted endpoint, and re-testing will fail again for the same reason.

   Confirm every LED goes dark while unplugged. Unplug at the deck end if a hub
   or KVM sits in between — a hub can keep the port powered for a moment and
   hide the "still painted" tell.

3. Re-check — but **only through a tool that waits for the replug**. Running the
   check yourself after plugging in lands during the boot re-enumeration, when
   the device is either gone or represented by a handle that is already dead,
   and will report a dead endpoint even when the deck is fine:

   ```powershell
   cargo run -p ss550-driver --example hardware_gate -- --wait-hotplug
   ```

   It prints `connected at t=+…ms`, paints two keys, and leaves them painted. If
   the writes land, the deck is back: go to §4.

4. **If `DIS` is still `0xE5` after a verified cycle, suspect the host before
   blaming the device.** `Get-PnpDevice -InstanceId "USB\VID_0200&PID_3000*"`
   must show `MI_00` as `OK`; a stalled endpoint still enumerates fine, so a
   clean PnP state proves nothing on its own, but a non-`OK` state points at
   Windows. Then reboot Windows: it clears host-side HID state and separates
   "host wedged" from "device wedged".

5. **If still stalled after a verified cycle *and* a reboot**, the device needs
   vendor firmware recovery through Stream Station. Stop sending writes and
   record the episode in `docs/protocol/INCIDENTS.md`.

`pnputil /restart-device "USB\VID_0200&PID_3000\..."` looks like a software
equivalent of step 2 but requires elevation and returns `Access is denied`
otherwise. Do not rely on it.

---

## 4. Render after recovery

The only valid order for one key:

```text
DIS                 wake
LIG <brightness>    brightness 0-100, wire byte [11]
BAT <len_hi><len_lo><firmware_key>   wire [11]=hi, [12]=lo, [13]=key (1-15)
<chunk>             up to 1024 JPEG bytes + report ID, zero-padded to 1025
STP                 ONE flush, after every key's payload
```

Then:

```powershell
cargo run -p ss550-probe --example test_write_path
```

The bottom-left key should turn white and stay painted (the example no longer
clears it).

---

## 5. Root cause model

### 5.0 What the device is on the bus

Measured with `identity_timeline`, which lists **every** device from vendor
`0x0200` regardless of PID or usage page:

```text
pid=0x3000 iface=1 usage_page=0x0001 usage=0x0006 "HOTSPOTEKUSB HID DEMO"
pid=0x3000 iface=0 usage_page=0xffa0 usage=0x0001 "HOTSPOTEKUSB HID DEMO"
```

The deck exposes two HID collections under one PID: a keyboard collection on
interface 1 and the vendor collection on interface 0. `iface=0 /
usage_page=0xffa0` is the one the driver opens, and the version probe must always
confirm that pair.

The product string is `HOTSPOTEKUSB HID DEMO`, which is what the OEM writes into
the descriptor, not a name this project chose.

When enumeration fails outright, the device node becomes
`USB\VID_0000&PID_0002` with `CM_PROB_FAILED_POST_START` (Code 43). That node has
no VID/PID at all, so **no probe that filters on `VID_0200` can see it** — a
"not present" result may mean "present but unable to report a descriptor".
Check with `Get-PnpDevice` before concluding the deck is unplugged.

### 5.1 What is measured

The deck **reboots itself while booting**, and it does so **more than once**. With
zero host writes, only `GET_REPORT` reads in between (`quiet_probe`):

```text
t=+ 1000ms  present=true  control_ok=true
t=+ 2063ms  present=true  control_ok=true
t=+ 3126ms  present=false            <- leaves the bus
t=+ 7366ms  present=false
t=+ 8426ms  present=true             <- back
```

A second run (`reboot_probe`): appeared at `+624 ms`, left at `+953 ms`, back at
`+4781 ms`. So the departure point is 1–3 s and the absence 4–5 s.

A third run showed the multi-step nature directly:
```text
t=+ 552ms  appeared
t=+1030ms  left the bus
t=+1859ms  appeared          <- intermediate; lasts < 502 ms
           fresh handle, HAN ok
t=+ 502ms after the handle   ERR 0x48F (device not connected)  <- it left again
```

A fourth run — on a **different physical USB port** — behaved very differently,
with zero host writes in either case:

```text
t=+  4921ms  both collections present
t=+ 73600ms  vendor interface (iface 0) disappears; keyboard interface stays
t=+ 73696ms  everything disappears          (96 ms after the vendor interface)
t=+ 77925ms  both come back
```

That is **68.7 s of stability**, not 1–3 s. So the retry storm is
port-dependent, which is why swapping the port is a diagnostic step and not a
superstition: a marginal port produces repeated re-enumeration, a good one
produces one boot and a long healthy period.

The ordering matters too: the **vendor interface drops before the device does**.
A whole-device power brownout would take both interfaces at once, so this looks
like the firmware resetting its own interfaces before the USB device goes away.

So the boot is: appear → leave → brief appearance → leave → settle. Stage 1
(the first appearance) is **writable**: the hardware gate accepted `DIS` + two
full image uploads and completed them at `t=+68 ms`.

Every earlier failure is now explained by handle lifetime, not by a protocol
mistake:

- a handle opened during stage 1 or at an intermediate appearance refers to a
  device instance that is about to disappear; using it afterwards returns
  `0x48F` (`WriteFile: ERROR_DEVICE_NOT_CONNECTED`) or `0x3E5`
  (`WaitForSingleObject` on a transfer that will never complete);
- re-opening during the reboot returns a handle to a device that is mid-reset,
  which is why `reopen_probe` failed three times in a row;
- the earlier "2.3 s window" was simply the end of stage 1.

**Practical rule:** require the device to be **continuously present for ~3 s**
before opening the handle. That is the only check that distinguishes the settled
state from an intermediate appearance.

### 5.2 The reset is triggered by idleness — and a heartbeat prevents it

Two runs, same port, same deck, **zero writes in one and one report every 500 ms
in the other**:

| Run | Host traffic | Outcome |
|---|---|---|
| `identity_timeline` | none at all, only enumeration reads | healthy **68.7 s**, then vendor interface gone, then the whole device |
| `hold_probe` | one `CRT\|DIS` every 500 ms | **180 s**, 360 reports, no drop |

So the deck does not reset on a fixed timer. It resets when the host goes quiet.
With continuous traffic it stayed up for the full three-minute test, well past the
68.7 s mark.

`hold_probe` used raw writes. [`Device::keepalive`] in `ss550-driver` implements
the same thing through the public API: it is throttled to
`DEFAULT_HEARTBEAT_INTERVAL` (2 s, deliberately far below the 68.7 s observed),
it never fires while an image is queued — a `DIS` inside a `BAT` → chunk → `STP`
transfer would corrupt it — and it does nothing before `initialize`, so a
sleeping deck stays asleep.

`heartbeat_gate` is the end-to-end check: it paints two corners and calls
`keepalive()` every 100 ms for three minutes.

**What this means for an app:** call `keepalive()` from the main loop. An app
that repaints constantly is already generating traffic, so the heartbeat stays
silent; an idle app must call it or the deck will reset and the handle will die
with `Ss550Error::TransportStalled`.

**The heartbeat must reach the deck, and for a while it did not.** On 2026-11-24
the controller held a session for 36 minutes with the window hidden in the tray
and then lost the deck with `0x48F` on a *read*. On 2026-11-25 it lost it every
one to three minutes for a whole session, and the log finally said why:

```text
06:33:55Z connected: 15 keys — 5 columns — 112x112 images
06:33:55Z heartbeat not writing: Asleep
```

`Asleep` is `initialized == false`, and `Device::keepalive` writes nothing in
that state. Two defects produced it, and either one alone was enough:

- `DeckHandle` in `deck-api` forwarded `keep_alive` but **not** `preflight`, so
  the trait's default answered `Ok(())` without writing. The window's preflight
  never reached the device — which also meant §6's sixth rule was never in force.
- `Device::preflight` wrote that same `CRT|DIS` and left `initialized` false, so
  even a preflight that did arrive would not have started the heartbeat.

That is why it looked intermittent: `initialized` only became true as a side
effect of a **paint**. A connect that painted something fed the deck and counted
65–78 heartbeats in five minutes; a connect with nothing to paint preflighted
into silence, the deck reset itself, and the handle died. Restarting reproduced
it exactly, which is why a restart never helped.

So the §5.2 model was right all along and the app simply never fed the deck. Both
halves are fixed, and the property is pinned by an integration test that goes
**through the handle**: a test against the driver alone passes while the seam
silently swallows the call.

Verify it by the log, not by the code: `heartbeat: N writes in the last 300s`
reads about 133 in five minutes once the deck is fed. Before the fix the same
line read 65–78 — the writes a paint happened to make — and every session ended
in a `0x48F` within minutes. After it, the first session ran nineteen minutes
with **one** drop, which reconnected on its own in fifteen seconds. That drop is
not explained yet: it happened with the heartbeat writing every two seconds, so
it is not the idle reset this section is about.

**`heartbeat: 0 writes` is not by itself a silent deck.** The counter moves only
on the ticks where the state is exactly `Due`. A deck that is painted at least
once per `DEFAULT_HEARTBEAT_INTERVAL` samples as `RecentWrite` every time, so the
heartbeat never needs to write and the counter stays at zero while the deck is
fully fed. A deck that is really not being fed logs a *different* line —
`heartbeat not writing: Asleep|ImagePending|Unreported` — and logs it on the
transition instead of on the count. So `heartbeat: 0` **with no `not writing`
line** means writes are landing. The independent proof is the clock: an unfed
deck drops off the bus within ~68 s, so a session that stays connected for
minutes with `0` was fed by something else.

### 5.3 `connect()` verified against a real boot

The settle rule was tested the hard way: the process was already watching the bus
**before** the deck was unplugged, so the first reappearance it saw was a boot
stage, not a settled device.

```text
unplug the deck now. Measurement starts when it comes back.
removed; plug it back in now
connected at t=+3217ms
painted WHITE on OpenDeck 0 at t=+3220ms
painted RED   on OpenDeck 14 at t=+3223ms
```

`SETTLE_TIME` is 3 s and the presence poll is 50 ms, so uninterrupted presence
would have returned at ~3050 ms. It returned at **3217 ms**, ~170 ms later. That
is consistent with **one brief disappearance absorbed** — `stable_since` reset
and the window restarted — but it is not proof: the driver keeps no transition
telemetry. Either way the outcome that matters is unambiguous: the handle opened
against the settled device and the first write landed 3 ms later, with no `0x48F`
and no `0x3E5`.

**The remembered path is not an exception.** A start at logon tried the path the
previous run had saved — a single `CreateFile`, no bus walk — and opened the deck
**one second after launch**, inside its own boot: `0x1F` and then `0x3E5` in a
loop every three seconds, for the whole night, because the retry counter reset on
each connection. Both halves are fixed: `connect_at_path_with` pays the same 3 s
of continuous presence before it opens anything, and the app only restarts its
backoff after a connection that lasted ten seconds. A path says *where* the deck
is, never that it finished booting.

This is the failure that made every earlier live test betray us — a handle opened
on an intermediate appearance is stale forever. It no longer is.

### 5.4a How fast the app notices a deck that comes back

Two different failures used to share one retry cadence, and the wrong half of it
decided how long the person waited:

- **The deck is not on the bus at all.** Nothing is opened and no report is sent,
  so there is nothing to protect: the offer is repeated every
  `ABSENT_RETRY_INTERVAL` (2 s, flat) instead of backing off. Once the deck
  appears, the usual 3 s settle runs and the handle opens.
- **The deck is present and refused a report.** This keeps the exponential
  backoff (`RETRY_INTERVAL` doubling to `MAX_RETRY_INTERVAL`, 60 s), because
  every rejected report extends the halt (§5.6).

Applying the backoff to both is what made a returning deck take up to 63 s to be
noticed — 60 s of delay plus the settle. The absence line is written at most once
per `ABSENT_LOG_INTERVAL` (60 s), so a day left unplugged costs a minute of
lines rather than tens of thousands.

### 5.3 Hypotheses eliminated by measurement

| Hypothesis | Probe | Result |
|---|---|---|
| USB selective suspend | `resume_probe` | control transfers never revive writes |
| wrong HID collection | `enumerate` | `usage_page=0xffa0`, correct |
| bare `HAN` handshake holds the endpoint | `handshake_probe` | closed at `3011 ms` |
| `CRT|CONNECT` keep-alive holds it | `keepalive_probe` | closed at `1203 ms` |
| unread interrupt IN blocks the firmware | `read_in_probe` | zero IN bytes ever; closed at `1510 ms` |
| reopening the handle heals it | `reopen_probe` | 3 reopens, all writes failed |
| the host causes the failure | `quiet_probe` | the deck leaves the bus with zero writes |

### 5.5 What remains open

- The exact idle threshold is unknown. It is somewhere below 68.7 s; the
  heartbeat interval is set well under that rather than tuned to it.
- `Device::connect()` waits for the deck to settle before opening, so connecting
  during boot no longer produces a stale handle. What it does **not** do is
  recover a handle that dies *after* connecting: the caller must drop the
  `Device` and call `connect()` again.
- `connect()` keeps no transition telemetry. A settle window that absorbed a
  flicker is indistinguishable from one that did not; the 3217 ms reading above
  is arithmetic, not observation.

### 5.6 The permanent half (still valid)

Independent of the reboot, the endpoint can end up **halted**, and Windows' HID
stack does not clear that on its own:

- While the firmware is in a good state, the interrupt OUT endpoint accepts
  1025-byte reports and completes them in `0 ms`.
- When the firmware **rejects** a report — wrong order, transfer already open,
  wrong length — the endpoint halts.
- Every later write then fails, in this process and in new ones, and the vendor
  app fails too. That is why the deck looks "dead but backlit" and why Stream
  Station behaves "as if it were closed".
- Only a real power cycle clears it.

**Known triggers:** sending `STP` (flush) *before* the payload chunk, and
sending `CRT|VER` — the firmware serves the version from a static identity
report and rejects a written `VER`. The firmware sees a commit or a request it
cannot serve, rejects it, and the endpoint halts. The next write returns `0x1F`,
then `0xE5` forever.

**Idleness is not required** to reach the failure state: after a verified 60 s
cycle with all keys blank, a probe that settled 10 s before its first write
still got an instant refusal, so the endpoint was already dead **before this host
sent anything**.

### 5.5 Probe inventory

Run the tool **first**, then replug; every one of these waits for the device.

| Probe | Question |
|---|---|
| `quiet_probe` | does the deck die with zero host writes? |
| `reboot_probe` | is the deck healthy after its boot re-enumeration? |
| `hotplug_probe` | how long is stage 1, measured from the first appearance? |
| `handshake_probe` | does the bare `HAN` handshake hold the endpoint? |
| `keepalive_probe` | does `CRT|CONNECT` hold it? |
| `read_in_probe` | does draining IN change anything? |
| `reopen_probe` | does re-opening the handle heal it? |
| `resume_probe` | is it USB selective suspend? |
| `idle_halt_probe` | is there an idle threshold? |

<!-- -->

---

## 6. Code rules that prevent a repeat

These are requirements, not suggestions:

1. **Never write `CRT|VER`.** The version is a static identity report
   available from `GET_REPORT` with no command. Writing it halts the endpoint.
2. **Validate the whole sequence before sending one byte.** `BAT` and its
   chunks and exactly one trailing `STP` must be built and checked atomically.
   A `STP` with no preceding `BAT` → chunks is a bug, not a user error.
3. **Never send `STP` unless the matching `BAT` was sent and all its chunks
   were written.** `Device::flush` is a no-op when nothing is queued.
4. **On any write error, mark the device wedged and stop.** No retry loop: each
   rejected report extends the halt. `Ss550Error::TransportStalled` names the
   recovery instead of a generic HID error.
5. **Never leave brightness at 0.** `initialize()` used to send `LIG 0` and
   rely on a later `flush()` to restore it; if the flush never landed, the deck
   sat dark with no signal. It no longer touches brightness at all.
6. **Preflight the transport** before a paint session: one harmless write that
   must complete, and a distinct error if it does not. A preflight that answers
   `Ok` without writing is worse than none: it reports an endpoint it never
   touched. It must also leave the deck **awake** — that `DIS` *is* the wake, and
   a driver that forgets it stops feeding the heartbeat (§5.2).
7. **Never keep a handle across the deck's boot re-enumeration.** `Device::connect`
   enforces this: it waits for [`SETTLE_TIME`] (3 s) of **continuous** presence
   before opening the handle it will use, and returns `DeviceNotFound` fast if
   the deck was never seen. `present → absent → present` alone is **not**
   sufficient — that exact pattern was measured landing on an intermediate
   appearance that lasted under 502 ms. Never open a handle yourself; use the
   driver.
8. **Feed the deck a heartbeat.** It resets itself after ~68 s of host silence,
   and the reset kills the handle. Call `Device::keepalive` once per main-loop
   frame; it is throttled internally to 2 s and never fires during an upload. An
   idle app that skips this will watch the deck die for no visible reason.
9. **A missing picture is a per-key failure, never a page failure.** One
   deleted file must not leave every key dark: the paint loop records the key,
   keeps going, and the sentence that names it is joined to the connect note,
   never replaced by it (`paint_page`, pinned by tests over a recording deck).
