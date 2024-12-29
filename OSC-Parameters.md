For compatibility, WlxOverlay-S implements OSC parameters based on the format used by XSOverlay.

### Overlay Parameters

These parameters are the same as those used in XSOverlay and OVR Toolkit:

- `isOverlayOpen` (bool) True if any overlay window is shown.
- `isKeyboardOpen` (bool) True if the keyboard is shown.
- `isWristVisible` (bool) True if the watch overlay is visible.
- `openOverlayCount` (int) The amount of open overlay windows.

### Device Parameters

- `headsetBattery`
- `hmdBattery`
- `leftControllerBattery` (float)
- `leftControllerCharging` (bool)
- `rightControllerBattery` (float)
- `rightControllerCharging` (bool)
- `tracker{n}Battery` (float) 1-indexed tracker device battery level, e.g. `tracker1Battery`, `tracker2Battery`
- `tracker{n}Charging` (bool) 1-indexed tracker device charging state, e.g. `tracker1Charging`, `tracker2Charging`
- `averageTrackerBattery` (float) Average battery level of all trackers.
- `averageControllerBattery` (float) Average battery level of controllers.
