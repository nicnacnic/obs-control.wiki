## Contents

## Editing The Config File
This bundle includes a config file which controls what the bundle will do. Note that the config file is in JSON format, so the syntax must be valid for the bundle to load. You can use a web app such as [JSONLint](https://jsonlint.com/) to check that the file is valid. If you haven't already, make sure to generate your config file by executing `nodecg defaultconfig obs-control` in your root NodeCG folder.

Open up `<path_to_nodecg/cfg/obs-control.json` with a text editor. The config file should look similar to this.
```json
{
  "autoRecord": false,
  "useRTMP": false,
  "RTMPServerURL": "rtmp://rtmp.example.com/live",
  "settingsPassword": "password",
  "speedcontrol": {
    "useSpeedcontrolData": false,
    "setRunnerStream": false,
    "setLayout": false
  },
  "obsWebsocket": {
    "address": "localhost:4444",
    "password": "password",
    "previewRefresh": 1000
  },
  "twitchSource": [],
  "RTMPSource": []
}
```
#### General
- `autoRecord`: Controls the [Auto Record]() feature. Default: false
- `useRTMP`: Use RTMP streams instead of Twitch. Default: false
- `RTMPServerURL`: The RTMP server to pull streams from. `useRTMP` must be set to true. Default: rtmp://rtmp.example.com/live
- `settingsPassword`: The password to the [advanced settings]() dialog. Default: password

#### Speedcontrol Settings
You must have the [NodeCG Speedcontrol](https://github.com/speedcontrol/nodecg-speedcontrol) bundle installed for these settings to have any effect. Enabling these settings without the bundle could cause NodeCG to crash. For more information, please see [NodeCG Speedcontrol Integration]().
- `useSpeedcontrolData`: Use data pulled from NodeCG Speedcontrol. Default: false
- `setRunnerStream`: Use the player's Twitch field to automatically set Twitch/RTMP streams. Default: false
- `setLayout`: Use the layouts field to automatically set the layout. Default: false

#### OBS Websocket Settings
- `address`: The address of your OBS Websocket instance. Use `localhost:4444` if running OBS on the same computer, or `<public_ip>:4444` if running on a different computer. Default: localhost:4444
- `password`: The password for your OBS Websocket instance. Highly recommended. Default: password
- `previewRefresh`: The time (in milliseconds) it takes to refresh the previews in the dashboard. Lower values are more performance intensive. Default: 1000

#### Source Information
- `twitchSource`: An array of browser source names to use with Twitch. To control audio, make sure `Control audio vis OBS` is checked in the source properties. Default: ["P1 Browser", "P2 Browser", "P3 Browser", "P4 Browser"]
- `rtmpSource`: An array of media source names to use with RTMP. Default: ["P1 Browser", "P2 Browser", "P3 Browser", "P4 Browser"]