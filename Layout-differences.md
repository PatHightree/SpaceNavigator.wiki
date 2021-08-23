Let's try to identify layouts (omitting buttons).

Named using report count (1/2) and if both parts are swapped (SS) or just one (S).

- 2SS (SpaceNavigatorHID)
  - tested by @krisrok (and presumably @PatHightree ?) using SpaceNavigator Compact, VID: 0x256f, PID: 0xc635
  - 2 reports:
    - report id 1 = translation XZY
    - report id 2 = rotation XZY
    - Z and Y swapped both times
- 1S (SpaceNavigatorWirelessHID and SpaceNavigatorEnterpriseHID)
  - is wireless tested? enterprised tested by @JiapengChi (hardware ids outstanding).
  - 1 report:
    - report id 1 = translation XZY and rotation XYZ
    - Z and Y swapped for translation only
- 1SS (forked SpaceNavigatorWirelessHID)
  - tested by two colleagues of mine (one of which is @ThomasRiml) using Universal Receiver, VID: 0x256f, PID: 0xc652
  - 1 report:
    - report id 1 = translation XZY and rotation XZY
    - Z and Y swapped both times
