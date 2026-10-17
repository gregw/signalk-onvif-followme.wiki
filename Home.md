**signalk-onvif-followme** is a Signal K server plugin that turns a fixed pan-tilt-zoom webcam
into a camera that follows one particular boat.

The camera is mounted ashore (a balcony, a clubhouse, a headland) and speaks ONVIF. The boat is
the Signal K server's own vessel, whose GPS position reaches the server as
`navigation.position`. While that boat is inside one of the zones drawn on the chart in
Freeboard, the plugin works out the bearing and range from the camera to the boat and steers
the camera to keep it in view, panning as it sails past and zooming as it comes closer or moves
away. When the boat leaves every zone the camera is released back to its own scan. A zone can
instead hold one fixed wide view, for places where the boat is too close for smooth panning.

The camera is calibrated by pointing it at a few waypoints and capturing where it was looking,
so no measurements of the mount are needed. Everything is set up and watched from the plugin's
webapp; the code and its README are in the
[repository](https://github.com/gregw/signalk-onvif-followme).

## Pages

- [Build brief](signalk-onvif-followme-brief): the original brief: goals, constraints, module
  layout, data model and control loop.
- [Design decisions](decisions): decisions made since the brief, with reasons. Where it differs
  from the brief, it wins.
- [Phase 0: camera and library findings](phase0): what was verified against the brief, the
  ONVIF library comparison, and how the VIP G28 camera actually behaves.
