# Identified 6DOF layouts (omitting buttons).

| Device | Product ID | Translation Report ID | Translation Swap | Rotation Report ID | Rotation Swap | Testers |
| --- | --- | --- | --- | --- | --- | --- |
| SpaceNavigator Compact | 0xC635 | 1 | XZ | 2 | XZ | @krisrok @PatHightree |
| SpaceNavigator Wireless (wired/wireless?) | 0x???? | 1 | XZ | 1 | | @JiapengChi |
| SpaceNavigator Wireless (wired) | 0xC62E | 1 | XZ | 1 | XZ | @ThomasRiml +1 |
| SpaceNavigator Enterprise (wired) | 0xC633 | 1 | XZ | 1 | XZ | @JiapengChi |
| --- | --- | --- | --- | --- | --- | --- |
| Universal Receiver (SpaceNavigator Wireless) | 0xC652 | 1 | XZ | 1 | XZ | @ThomasRiml +1 |

Note: Not all listed devices are supported via this repository. Some implementations might be limited to specific forks or branches.

# Universal Receiver
Universal Receiver can be used for different device models.
Open questions:
- Does the Universal Receiver just forward the incoming data?
  - If so, how can we identify the actual device "behind" the receiver (and by that choose the matching layout)?
- Or does data get converted into a unified format?