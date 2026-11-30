# Design decisions

Decisions made after the brief, with the reason. The brief stays as written; where this file
differs, this file wins.

## 2026-10-17: Plugin state outside the options store

State (cameras, zones, calibration, settings) lives in `<plugin data dir>/state.json`, not
the plugin options file the brief names. The admin UI's plugin config form rewrites the
options file on submit, which could discard webapp-edited state. Atomic writes as before.

## 2026-10-17: Calibration per camera, with optional zone override

The brief binds calibration to a zone. Since the camera is fixed, pan(bearing) is the same
physical relationship in every zone, so per-zone sets would mean re-capturing the same
landmarks. Every camera owns a calibration set used by all its zones; a zone may opt into
its own set (`calibrationOverride`) when a local fit aims better. Samples stay
coordinate + PTZ only, derived bearing/range on read.

2026-10-18: the zone override was removed (Greg: calibration is complex enough without
it). One set per camera, used by every zone. Loading state or importing a file drops any
zone-owned set and `zone.calibrationId`.

## 2026-10-17: Zone modes: followme and fixed

`mode` is a tagged union. Besides `followme`, a `fixed` zone has one stored view
`{x, y, zoom}` used for any target position inside it: a wide view where following would
pan too jerkily (target too close to the camera). The view is captured from the camera's
current position in the webapp.

## 2026-10-17: Overlapping zones and hysteresis

Resolves the brief's deferred decision 2. Per camera (lib/engine/zones.js):

- Sticky: the active zone stays active while the target is inside it, even if it is also
  inside another zone. Drawing neighbouring zones to overlap is the zone to zone hysteresis.
- Priority: entering from outside, or after leaving the active zone, the matching zone with
  the lowest `priority` number wins (ties by id).
- Hold: any change, including entry from and release to no zone, only after the same outcome
  has held for `holdS` (default 5 s). A flip-flop restarts the hold. This covers what
  overlaps cannot: jitter at an outer edge (zone to no zone) and single bad fixes.
- Zones without a polygon never match.

`holdS` is a global setting, editable in the webapp.

An edge margin (enter only when inside by N metres, leave only when outside by N) was
implemented and dropped the same day: overlaps already give zone to zone hysteresis, and the
hold covers the outer edge and bad fixes.

## 2026-10-17: Zones are named by their region

A zone has no name of its own: it shows its region's name, snapshotted with the polygon
(`geometry.refName`), so renaming the region in Freeboard does not rename the zone until
the zone is saved again. A region is therefore required, and a camera has at most one zone
per region. Saving a zone re-copies the region's current polygon and name; if the region
was deleted in Freeboard, the copy is kept. Older state files lose their free text zone
names on load, and any zone without a region is dropped (logged).

## 2026-10-17: Calibration model (lib/engine/calibration.js)

1D piecewise linear, as the brief says, with two refinements:

- tilt is interpolated against the depression angle atan(height / range), not range. For a
  level mount tilt is close to linear in that angle and strongly non-linear in range, so
  fewer samples are needed. With camera height 0 it falls back to range.
- pan is unwrapped across north (bearings) and across the camera's +-1 seam (pan values),
  so a sampled arc through either stays continuous.

Outside the sampled arc pan extrapolates linearly from the end segment; tilt and zoom hold
the end values. Both are flagged in the result. Two samples at distinct bearings minimum.

2026-10-19: replaced by a local fit (below).

## 2026-10-19: Calibration from the 3 nearest samples

The bearing-ordered model let one sample bend the aim for every target in its bearing slot,
at any range. On the harbour camera a sample 190 m out, about 7 m from where it was placed,
pulled targets 2.7 km away by 1 degree. Samples span 190 m to 8 km, so a small position error
in a near one is a large angle error.

Now each target takes the 3 samples nearest it on the chart (geodesic distance) and fits each
axis with a least squares straight line through them: pan against bearing, tilt against
depression (range at zero height), zoom against range. A sample affects only targets near it.
Where the neighbours are too close together to fix a slope (pan 1 degree, tilt 0.02 degree of
depression or 20 m, zoom 20 m) the axis keeps the slope through all samples and fits only the
offset. Beyond the neighbours' span all three axes extrapolate and are flagged; tilt and zoom
no longer clamp. Test aim names the 3 samples used. Two samples at distinct bearings minimum,
as before. N is a parameter of buildCalibration, 3 by default (Greg's choice).

## 2026-10-19: Smallest containing triangle, nearest 3 outside

Same day, refining the above: a target inside the calibrated area is aimed by barycentric
interpolation in the smallest triangle of samples that contains it, so nothing inside is
extrapolated. Greg accepts the step in aim when the target crosses into another triangle, as
long as it is not frequent; the controller's deadband limits it further.

- Triangle choice is on the chart (east/north metres about the camera), by perimeter. In view
  angles depression squeezes the far field, so the smallest triangle there spanned 80 degrees
  of bearing between far samples. By chart area a thin sliver won: on the harbour camera,
  darling (7.8 km), penguin and 40baskets (60 degrees away) beat penguin, bomborraW, middle.
- Weights are taken in view angles for the chosen triangle: (bearing, depression) for pan and
  tilt, exact for a linear camera; (bearing, range) for zoom. Near an edge a weight can be
  slightly negative, since edges are not straight in those planes.
- Brute force over all triangles: O(n^3), trivial for tens of samples.
- Outside every triangle: the 3 nearest samples with least squares lines, as above, flagged.

## 2026-10-17: Test aim

`POST /cameras/:id/aim-test` picks the zone for a single position (containment, then
priority; no hold) and moves the camera as followme would. The webapp offers every
waypoint and re-reads it from Signal K on each test (and on each capture), so a waypoint
can be moved in Freeboard and tested again without reloading.

## 2026-10-17: Export and import

From the webapp, not the admin UI plugin config (a schema form: no file transfer, and
submitting it restarts the plugin and rewrites the options file).

Export file version 2 holds all configuration except camera passwords: cameras
(connection and position), settings, zones and calibration sets. Import replaces it all
after a confirmation naming what is lost; the file is fully validated first and applied in
one atomic save. Each imported camera keeps the password stored on this server under the
same id; a camera new to the server has none and the result lists it (`needPassword`). A
password present in a file is ignored. Version 1 files (zones and calibration only, first
format) still import and leave cameras and settings alone. The ONVIF library choice is a
plugin option in the admin UI and is not part of the file.

## 2026-10-17: Follow loop (lib/plugin/follower.js, lib/engine/controller.js)

- Self `navigation.position`, `navigation.courseOverGroundTrue`, `navigation.speedOverGround`
  through `app.subscriptionmanager.subscribe` (as signalk-nemesis on the same server).
  Fix age from receipt time.
- Every 1 s per camera (was 250 ms; 2026-10-18, to save CPU and power on the Pi, and the
  GPS gives 1 Hz fixes anyway): zone (selector on the actual position, hold applies), aim (on
  the position predicted `leadS` ahead along COG/SOG), controller (per axis deadband held
  at the last commanded value; min interval; optional wait for idle), AbsoluteMove with
  optional speed. Outside all zones nothing is sent. A tick is skipped while the previous
  one for that camera is running.
- During the release hold the zone stays active, so the camera keeps following a little
  past the edge rather than freezing at it.
- Off by default (`followEnabled`). Any manual camera command pauses following on that
  camera for 30 s; Resume ends the pause. Switching off resets zone and last move.
- All motion knobs are settings, tuned in the webapp: leadS 2, minIntervalS 1,
  panDeadband 0.003, tiltDeadband 0.003, zoomDeadband 0.02, speed camera default,
  waitIdle false, staleS 10. Defaults are guesses until tried on the water: in particular
  whether this camera accepts a new AbsoluteMove mid-move (Phase 0 did not test it).
- At constant range the pan deadband sets the update rate: 5 m/s at 1 km crosses 0.003
  every ~1.9 s, giving ~0.5 degree steps.

## 2026-10-17: Fixed zone keepalive

A fixed zone re-sends its view every `holdS` seconds (at least 1 s) while the boat stays in
it, so the camera's own scan does not resume. Follow zones still send nothing while the
aim is inside the deadband (brief: release, not hold); the same keepalive could be enabled
for them if a slow or stationary boat lets the scan take over.

## 2026-10-26: Per-zone motion (lib/engine/motion.js)

Following with the global deadband loop sent pan, pause, pan, and at the speed setting then in
use (0.003, about 0.3 deg/s) could not keep up. A followme zone now chooses how it moves the
camera in `mode.motion = {type, ...params}`; a parameter it leaves out takes the default, so
existing zones are unchanged:

- `deadband` (no motion set is this): the original loop. Its parameters (leadS,
  minIntervalS, pan/tilt/zoom deadbands, speed, waitIdle) default to the global settings,
  now titled Follow defaults.
- `paced`: every tick, GetStatus for where the camera is, then one AbsoluteMove to the aim at
  the boat `lookaheadS` (default 2 s) ahead, each axis at the speed that gets there in
  `lookaheadS`. The next tick re-targets before arrival, so the camera keeps moving and its
  speed changes only as the boat's bearing rate does; a lag closes at lag / lookaheadS per
  second. `maxSpeed` (1) caps catching up; zoom has its own `zoomDeadband` (0.02) against zoom
  and focus hunting, and `zoomSpeed` (1). If GetStatus fails the last target sent stands in.
- Rate to speed goes through the camera's `speedTable` ([speed, units/s] pairs; default the
  motion probe's AbsoluteMove measurements, phase0.md). Tilt uses the pan table (unverified).
- Paced uses AbsoluteMove, not ContinuousMove velocity control, because on this camera
  ContinuousMove speed depends on zoom (3.2 times slower at zoom 0.8), tops out at about
  12 deg/s, and a zoom-only command stops the pan; AbsoluteMove speed does not depend on zoom,
  reaches about 0.45 units/s, and chains smoothly. Velocity control can be added as another
  motion type if a camera needs it.
- Unknown keys and the other type's parameters are refused, not ignored. Fixed zones have no
  motion.

## 2026-10-26: Several cameras in the webapp

The plugin always kept cameras, a calibration per camera, and a camera per zone; the webapp
now shows them. A header picker (with two or more cameras) chooses the camera for the view,
jog, calibration, test aim and follow status, remembered per browser. The camera form adds
and deletes cameras (not one a zone uses). The zones table lists every camera's zones with a
camera select; a camera still has at most one zone per region, so the same region can have a
zone on each camera.

## 2026-11-30: Far field motion (open)

Paced follow pans in visible jumps at long range (phase0.md, "Slow pan probe"): the camera's
slowest AbsoluteMove is 0.00166 units/s and it holds small AbsoluteMove target changes until
they reach about 0.0005 units. ContinuousMove pans smoothly at zoom 1 down to 0.00028 units/s.

At zoom 1 ContinuousMove does not move below v 0.004, holds a floor of 0.00028 units/s up
to v 0.02, and is about 0.0161 x v above (phase0.md). Greg's constraints for the solution,
any of which may be used:

- An algorithm with a deadzone is fine; make it angular so it scales with distance.
- A separate zone further from the camera, with its own tracking style.
- When the boat is far away, longer holds with bigger, slower moves are fine. Paced was made
  for close in views, where the camera could not keep up.

Decided (Greg, same day): a third followme motion type, `velocity` (lib/engine/motion.js),
chosen per zone, so far zones use it and near zones keep paced. Every tick: GetStatus, the aim
at the boat `leadS` (1 s) ahead and 1 s further on for the aim's rate, then per axis:

- Track: needed rate q = aim rate + error / `correctionS` (5 s). At or above the floor,
  ContinuousMove v = q / gain(zoom), at least v 0.005.
- Below the floor: move at the slowest rate until `deadzone` ahead of an aim moving the same
  way (or just reaching one standing still), hold, move again once `deadzone` behind. An aim
  coming back toward the camera is waited for. The share of time moving is the rate over the
  floor (79% for the jackson case); the deadzone sets the cycle length (about 9 s moving and
  2.5 s holding at 0.05 degrees).
- `deadzone` is an angle (radians on the wire, degrees in the webapp), converted to pan units
  with the calibration's global pan slope, so it scales with distance in metres. Tilt uses the
  same scheme with `tiltDeadband` in tilt units (0.002, above the 1/950 tilt readback step),
  and the pan gain (wrong at zoom 1, see below). Zoom: `zoomVelocity` (0.05) once past
  `zoomDeadband` (0.02), until within a quarter of it or past the aim. Pan and zoom always go
  in one command, since a zoom-only ContinuousMove stops the pan.
- gain(zoom) interpolates 0.067 (zoom 0.25), 0.0208 (0.8), 0.0161 (1). The floor 0.00028
  units/s and the dead zone below v 0.004 are measured at zoom 1 only and used at every zoom
  (TODO(verify)). Constants in motion.js, not a per-camera table yet.
- Every ContinuousMove has a 3 s timeout; while any axis moves it is re-sent each tick (no
  hitch, motion probe run 1). All axes holding: one Stop. Leaving the zone, losing the fix,
  turning off, an aim error, no status read, or a zone switched to another motion: Stop.

First run on jackson (Greg, 2026-12-01): no less jerky, maybe more. The follow debug log
showed two causes:

- At its slowest rate the camera pans in small visible increments, so a slow catch steps.
  Added `catchRate` (0.15 deg/s, radians/s on the wire, through the pan slope like
  `deadzone`): below it the aim is not tracked; the camera moves at the catch rate to
  `deadzone` ahead, then holds while the boat crosses the frame. Greg's preference: move a
  little faster in advance of the boat and wait longer. 0 gives the camera's slowest.
  TODO(verify): the slowest rate that pans smoothly at zoom 1.
- Tilt hunted. At zoom 1 a v of 0.0174 tilted about 0.0023 units/s, about 9 times the pan
  gain assumed, so one tick overshot past the deadband and the correction tracked back.
  Tilt is now its own rule: start past both `tiltDeadband` and one tick's movement, at the
  slowest v; stop when less than half a tick's movement is left. The overshoot is then below
  the start threshold. The tilt rate starts at 0.0023 units/s and is learned from the
  readback over full ticks at the slowest v. If it still misbehaves, the fallback is the
  previous tilt (Greg).

Paced is unchanged. Its speed table is wrong below speed 0.003 (every lower speed moves at
0.00166 units/s), which matters only for rates paced cannot do smoothly anyway.
