#### SendOscValue
This requires WlxOverlay-S to be built with the `osc` feature, which is enabled by default.

Sends an arbitrary OSC parameter to the `osc_out_port` set in the config file (default: `9000`). Values can be any of the following types: `Bool`, `Float`, `Int`, `String`, and multiple values can be sent to the same parameter at once.

**Set a VRChat [avatar parameter](https://docs.vrchat.com/docs/osc-avatar-parameters#avatar-parameters--config-files) `VRCEmote` to `2`:**
```yaml
      - type: SendOscValue
        parameter: "/avatar/parameters/VRCEmote"
        values:
          - type: Int
            value: 2
```

**Send a message to VRChat's [chatbox](https://docs.vrchat.com/docs/osc-as-input-controller#chatbox):**
```yaml
      - type: SendOscValue
        parameter: "/chatbox/input"
        values:
          - type: String
            value: "OSC chatbox text"  # text to send
          - type: Bool
            value: True  # send immediately without opening the chatbox
          - type: Bool
            value: True  # play chatbox noise
```
