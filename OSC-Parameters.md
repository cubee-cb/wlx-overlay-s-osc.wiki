For compatibility, WlxOverlay-S implements OSC parameters based on the format used by XSOverlay.

### Overlay Parameters

These parameters are the same as those used in XSOverlay and OVR Toolkit:

- `isOverlayOpen` (bool) True if any overlay window is shown.
- `isKeyboardOpen` (bool) True if the keyboard is shown.
- `isWristVisible` (bool) True if the watch overlay is visible.
- `openOverlayCount` (int) The amount of open overlay windows.

### Device Parameters

- `headsetBattery` (float) The battery level of the headset.
- `hmdBattery` (int 0-100) OVR Toolkit compatibility: The battery level of the headset.
    - This may change in the future, as OVR Toolkit's docs state this parameter is a float 0-1.
- `headsetCharging` (float) True when the headset is charging.
- `leftControllerBattery` (float) The battery level of the left controller.
- `leftControllerCharging` (bool) True when the left controller is charging.
- `rightControllerBattery` (float) The battery level of the right controller.
- `rightControllerCharging` (bool) True when the right controller is charging.
- `tracker{n}Battery` (float) 1-indexed tracker device battery level, e.g. `tracker1Battery`, `tracker2Battery`
- `tracker{n}Charging` (bool) 1-indexed tracker device charging state, e.g. `tracker1Charging`, `tracker2Charging`
- `averageTrackerBattery` (float) Average battery level of all trackers.
- `averageControllerBattery` (float) Average battery level of controllers.
