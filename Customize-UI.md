
#### Overlay
These work on windows created with ShowUi / ShowMirror, as well as built-in overlays.

A showcase of this can be found on the `kbd` button in [watch.yaml](https://github.com/galister/wlx-overlay-s/blob/f4b10f825e010ef48c2e9573343385328a32ea6c/src/res/watch.yaml#L26).

#### SendOscValue
This requires WlxOverlay-S to be built with the `osc` feature, which is enabled by default.
Sends an arbitrary OSC parameter to the `osc_out_port` set in the config file (default: `9000`). It supports sending multiple values to the same parameter, which can be any of the following types: `Bool`, `Float`, `Int`, `String`.

**Set a VRChat avatar parameter "theme" to 2:**
```yaml
      - type: SendOscValue
        parameter: "/avatar/parameters/theme"
        values:
          - type: Int
            value: 2
```

**Send a message to VRChat's chatbox:**
```yaml
      - type: SendOscValue
        parameter: "/chatbox/input"
        values:
          - type: String  # text to send
            value: "OSC chatbox text"
          - type: Bool  # send immediately
            value: True
          - type: Bool  # play chatbox noise
            value: True
```

#### Internal Use

There are some types that are meant to be used internally, but feel free to use them, too. See: [ButtonData, ButtonAction](https://github.com/galister/wlx-overlay-s/blob/main/src/gui/modular/button.rs)
