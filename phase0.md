# Phase 0: verification log and findings

## Brief assumptions checked (2026-10-17)

| Claim in brief | Checked against | Result |
|---|---|---|
| `onvif` (agsh) latest stable is 0.8.3, published 2026-09-07 | `npm view onvif time dist-tags` | Confirmed. Deps: `xml2js ^0.6.2`; engines node >=14. Ships a `promises/` wrapper. |
| 1.0.0-rc.3 published 2026-09-24, RC only | same | Confirmed, no 1.0.0 final. TypeScript rewrite, new promise `Onvif` class plus a `compatibility/` Cam shim; uses `fast-xml-parser`; node >=18. |
| agsh method names getStatus/absoluteMove/continuousMove/stop/getSnapshotUri | `node_modules/onvif/lib/ptz.js`, `media.js` at 0.8.3 | Confirmed on `Cam.prototype`, callback style `(err, data, xml)`. |
| signalk-onvif-camera 1.3.2 vendors node-onvif with full PTZ surface, MIT | tarball `dist/lib/modules/service-ptz.js`, `LICENSE` | Confirmed: AbsoluteMove, RelativeMove, ContinuousMove, Stop, GetStatus, presets, Get{Snapshot,Stream}Uri. MIT, (c) Futomi Hatano, Karl-Erik Gustafsson. |
| npm `node-onvif` as fallback | `npm view node-onvif` | 0.1.7, last modified 2022. The vendored copy is the better fallback. |

Brief over-absolute points relaxed: the rc line is included as a third, watch-only backend (`agsh-rc`) so the library decision rests on results, not on the version rule.

## Library quirks found reading the source

- agsh 0.8.3 `getStatus` defaults a missing Position to 0 (`res.position?.panTilt?.$?.x ?? 0`). The adapter therefore normalises from raw XML (`lib/adapter/onvif-xml.js`), where missing is `null`.
- agsh `onvif/promises` resolves with the parsed data only and drops the raw XML, so the adapter uses the callback API.
- agsh 0.8.3 uses Media2 automatically when advertised; profile parsing handles both Media1 and Media2 shapes.
- rc.3 `continuousMove` timeout is milliseconds; vendored node-onvif `Timeout` is whole seconds.
- Vendored node-onvif `absoluteMove` always sends Zoom; `continuousMove` omits Zoom when 0. Vector key is `z`, not `zoom`.
- ONVIF schema spells `DefaultAbsolutePantTiltPositionSpace` (sic).

## Camera

- VIP G28_VSIPPTZ-4IRC-I, ONVIF 23.06 (V3.1.0.1664296), at 192.0.2.64.
- ONVIF device service on port 80, `/onvif/device_service` (unauthenticated GetSystemDateAndTime answers; 8000/8080/2020/8899/5000 closed).
- Camera clock is NTP, matched local UTC within seconds (WS-Security digest is clock sensitive).
- Without credentials all three backends get a 401 at connect, as expected.
- GetDeviceInformation: manufacturer "General", model G28_VSIPPTZ-4IRC-I, firmware 3.200.101B000.0.R, build 2024-12-11.
  The RTSP path `/cam/realmonitor?channel=1&subtype=0` matches Dahua's URL scheme, so this is probably a Dahua OEM
  (inference from the URL only, not verified).
- Services (GetServices): device, media (ver10), media2 (ver20), ptz (ver20), imaging, analytics, events, deviceIO,
  all plain http on port 80.

## Probe run 1 (2026-10-17T03:32Z, reports/2026-10-17T03-33-37-511Z)

| Test | agsh 0.8.3 | agsh-rc 1.0.0-rc.3 | node-onvif (vendored) |
|---|---|---|---|
| 1 Connect, GetDeviceInformation | PASS | PASS | PASS |
| 2 Profiles, PTZ configurations | PASS | FAIL | PASS |
| 3 Configuration options | PASS | FAIL | PASS |
| 4 GetStatus Position | PASS | FAIL | PASS |
| 5 AbsoluteMove readback (gate) | **PASS** | SKIP | **PASS** |
| 6 ContinuousMove + Stop | PASS | FAIL | PASS |
| 7 Snapshot | FAIL (TLS) | FAIL (TLS) | FAIL (TLS) |
| 8 RelativeMove | PASS | FAIL | PASS |
| 9 GetStreamUri | PASS | PASS | PASS |

**Gate passed.** AbsoluteMove is honoured and GetStatus reads back the real position: the settle samples show the
mount travelling through intermediate values (e.g. -0.359, 0.115, 0.453, then 0.5), not an echo of the command.
Final readback equals the commanded value exactly (error 0.0000 on all 4 targets, both libraries).

Findings for the calibration and controller design:

- Profile `MediaProfile00000`, PTZ configuration `00000`, 3 profiles.
- Command space: pan [-1, 1], tilt [-1, 1] (PositionGenericSpace), zoom [0, 1] (ZoomSpaces PositionGenericSpace).
  The mapping of [-1, 1] to degrees is not known yet; calibration is in this normalised space anyway.
- GetStatus reports pan, tilt and zoom. MoveStatus is per axis (`panTilt=... zoom=...`).
- Timing: the position reaches the target in about 1.5 to 2 s for a 1.0 pan move, but MoveStatus stays MOVING for
  another 2 to 3 s. Full settle (IDLE) took 3.3 to 5.3 s. The controller's "no overlap" rule should key on
  MoveStatus IDLE, and the min command interval should be at least that long, or AbsoluteMove must be safe to
  supersede mid-move (untested).
- ContinuousMove at v=0.3 pans about 0.05 units/s; Stop is immediate (coast 0.0000 to 0.0003).
- RelativeMove in TranslationGenericSpace moves in position units (step 0.05 gave 0.0500).
- The camera also offers `TranslationSpaceFov` for RelativeMove: field-of-view relative translation, directly useful
  for Frigate-style "centre this pixel" fine correction later.
- Snapshot URI is `https://192.0.2.64/onvif/snapshot?channel=1&subtype=0` with a self-signed certificate and MD5
  Digest auth. The same path also answers on plain http with the same Digest challenge. The adapter now
  accepts a self-signed certificate only when the snapshot host is the camera's own hostname (see run 2).
- Stream URI: `rtsp://192.0.2.64:554/cam/realmonitor?channel=1&subtype=0&unicast=true&proto=Onvif`.
- GetStatus `UtcTime` is one hour ahead of real UTC (04:32Z reported at 03:32Z): the camera appears to apply DST to
  its "UTC". Never use camera timestamps; use our own clock.
- agsh-rc 1.0.0-rc.3: profiles work, then every PTZ request fails with "socket hang up" (cause found in run 2).

Library decision: agsh `onvif` 0.8.3 primary, as the brief proposed, now on evidence. Vendored node-onvif is an
equally working fallback on this camera. rc.3 does not drive this camera's PTZ.

## Probe run 2 (2026-10-17T03:39Z, reports/2026-10-17T03-39-10-821Z, `--only 4,7 --no-move`)

- Test 7 snapshot: PASS on all three backends. About 448 KB JPEG, Digest auth, self-signed TLS accepted.
- Test 4: PASS on agsh and node-onvif; rc.3 still fails with "socket hang up".
- rc.3 cause, from the captured request: the PTZ body is `<GetStatus xmlns="undefined">`. In
  `node_modules/onvif-rc/build/ptz.js:31` the PTZ class calls `super(onvif, 'PTZ')`, but `service.js` keys
  `XMLNS` by lowercase `ptz`, so the namespace lookup gives undefined. The camera drops the connection.
  This is an upstream bug in 1.0.0-rc.3 and does not depend on the camera. Not patched locally.

**Phase 0 complete.** Every brief test passes on agsh 0.8.3 and on the vendored node-onvif.

## Motion probe (2026-10-26, tools/motion-probe.js)

Two runs on the Phase 0 camera through agsh, as a restricted account `viewer` from the
camera's ONVIF user list (separate from its web accounts), which could move the camera. Rates in normalised units per second;
about 180 degrees per pan unit is the calibration's estimate, not a camera fact.

Run 1, home zoom 0.25 (reports/2026-10-25T21-31-31-267Z-motion, full):

- ContinuousMove pan and tilt are linear, rate about 0.067 x v, up to 0.066 units/s at v=1
  (about 12 deg/s). 12 distinct rates for 12 velocities: no quantised speed steps. Both
  directions within 2%.
- Motion starts 350 to 450 ms after the command (includes one GetStatus round trip).
- Re-sending the same ContinuousMove every second: rate within 8% (500 ms windows), no hitch.
- Doubling the velocity: the new rate within 10% after 205 ms.
- Zoom ContinuousMove: zoom in 2.5 to 5 times faster than out; v 0.05 and 0.1 the same.
- A zoom-only ContinuousMove (PanTilt omitted from the Velocity) stops the pan, and the pan
  does not resume when zoom stops: an omitted axis is stopped, not left alone.
- A pan + zoom ContinuousMove: the pan slowed 11% as zoom went 0.248 to 0.288, and stayed slower.
- AbsoluteMove speed (generic speed space) to pan rate: 0.003 -> 0.0017, 0.01 -> 0.0104,
  0.03 -> 0.0344, 0.1 -> 0.118, 0.3 and 1 at least 0.21 and 0.27 (too fast to fit cleanly).
  The plugin's speed setting of 0.003 at the time was about 0.3 deg/s: why it could not keep up.
- AbsoluteMoves re-targeted every second at speed 0.01, each to where the last would reach:
  0.0099 units/s, 500 ms windows 0.0082 to 0.0108, none below half: they chain smoothly
  (about 15% slower in the 250 ms after each command).
- GetStatus round trip p50 137 ms, p95 204 ms; the pan read changed on every read while moving.

Run 2, home zoom 0.8 (reports/2026-10-25T21-42-45-928Z-motion, pan curve and AbsoluteMove):

- ContinuousMove pan at v=1 is 0.0208 units/s, 3.2 times slower than at zoom 0.25: the
  camera scales ContinuousMove speed with zoom.
- AbsoluteMove rates unchanged (0.0104, 0.0341, 0.1195 at 0.01, 0.03, 0.1; 0.447 at 1): its
  speed does not depend on zoom. Chained moves smooth again (0.0091 to 0.0108).
- One GetStatus took 1844 ms (p50 141 ms).

Consequence: the paced motion (decisions.md, "Per-zone motion") uses chained AbsoluteMoves,
with these rates as the default speed table. Not measured: AbsoluteMove tilt and zoom rates,
and how far GetStatus lags the mount while moving.

## Slow pan probe (2026-11-30, tools/motion-probe.js)

Why: on the water, paced follow in the jackson zone at about 5.9 km showed pan, hold, pan,
visible in 8x playback. The follow debug log (simulated boat, same path, 4.1 m/s) showed a new
AbsoluteMove every second at speed 0.001, the aim advancing about 0.00022 units/s, while the
pan readback moved 2 or 3 quanta of 1/4500 unit every 2 to 3 s and pan/tilt reported IDLE
every 5 s.

Run at home x=0.81 y=0.906 zoom 1, the jackson view, through agsh
(reports/2026-11-30T01-54-57-145Z-motion, tests slow-abs, slow-chain, slow-cont):

- One AbsoluteMove of 0.02 units at speed 0.0002, 0.0005, 0.001 and 0.003: all 0.00166 to
  0.00167 units/s. This is the slowest AbsoluteMove the camera does; speeds below 0.003 are
  not slower. The default speed table (motion.js) interpolates below 0.003 and is wrong there.
- AbsoluteMove every 1 s, each 0.00022 units further and 2 s ahead (paced follow on a distant
  boat), at the same four speeds: the average rate is right (0.00022 units/s) but the pan
  readback holds 2.5 to 3 s and then jumps 0.0004 to 0.0007 units, at every speed. pan/tilt
  reads MOVING while standing still, so moveStatus does not show the holds. The firmware
  appears not to act on a new AbsoluteMove target until it is about 0.0005 units (about 0.1
  degree at 180 degrees per unit) from the current position. TODO(verify): the threshold is
  inferred from the readback, not measured directly.
- ContinuousMove at zoom 1: v 0.001 and 0.002 do not move (100% IDLE, no readback change).
  v 0.005 and 0.01 both 0.00028 units/s: a floor, and quantised at the low end (at zoom 0.25
  the curve was linear from v 0.01). The readback changes by one fine step (about 1/18000
  unit) on nearly every read, about every 250 ms, with no holds: smooth.
- The readback quantum differs between runs: 1/4500 unit in the follow log, 1/18000 here.
  TODO(verify): whether it depends on zoom, speed or direction.
- GetStatus round trip p50 112 ms, p95 268 ms, max 1207 ms.

Second run, same home (reports/2026-11-30T02-10-30-363Z-motion, test slow-curve):
ContinuousMove pan at zoom 1, v 0.003 to 0.1, 10 s each way.

- v 0.003: no motion either way. v 0.004 moves: the dead zone ends between 0.003 and 0.004.
- v 0.004 to 0.02: all 0.00028 units/s (about 0.05 deg/s at 180 degrees per unit), the floor.
- Above: 0.03 -> 0.00045, 0.05 -> 0.00078, 0.075 -> 0.00122, 0.1 -> 0.00161 units/s, about
  0.0161 x v. With 0.067 x v at zoom 0.25 and 0.0208 at v=1 at zoom 0.8 (motion probe runs 1
  and 2), the gain falls with zoom.
- Every level is smooth: the readback changes on nearly every read (holds 220 to 290 ms mean,
  about the read interval), steps 1/18000 to 0.0006 units. Both directions within 1%.
- Motion starts 300 to 455 ms after the command (includes a GetStatus round trip).

Consequence: chained AbsoluteMove cannot pan smoothly at a distant boat's rate on this
camera; no paced setting changes that. ContinuousMove pans smoothly at any rate from 0.00028
units/s up, and below that only by alternating moving at the floor with holding. Not measured:
the floor and dead zone at zooms other than 1.
