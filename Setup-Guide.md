## Contents
- [Editing The Config File](https://github.com/nicnacnic/obs-control/wiki/Setup-Guide#editing-the-config-file)
   - [General](https://github.com/nicnacnic/obs-control/wiki/Setup-Guide#general)
   - [OBS Websocket](https://github.com/nicnacnic/obs-control/wiki/Setup-Guide#obs-websocket-settings)
   - [Scenes](https://github.com/nicnacnic/obs-control/wiki/Setup-Guide#scenes)
   - [Sources](https://github.com/nicnacnic/obs-control/wiki/Setup-Guide#sources)
- [Auto Record](https://github.com/nicnacnic/obs-control/wiki/Setup-Guide#auto-record)
- [Settings](https://github.com/nicnacnic/obs-control/wiki/Setup-Guide#settings)
- [Using Speedcontrol Integration](https://github.com/nicnacnic/obs-control/wiki/Setup-Guide#using-speedcontrol-integration)
- [Security](https://github.com/nicnacnic/obs-control/wiki/Setup-Guide#security)
- [User Guide](https://github.com/nicnacnic/obs-control/wiki/Setup-Guide#user-guide)

## Editing The Config File
This bundle includes a config file which controls what the bundle will do. Note that the config file is in JSON format, so the syntax must be valid for the bundle to load. You can use a web app such as [JSONLint](https://jsonlint.com/) to check that the file is valid. If you haven't already, make sure to generate your config file by executing `nodecg defaultconfig obs-control` in your root NodeCG folder.

Open up `<path_to_nodecg/cfg/obs-control.json` with a text editor. The config file should look similar to this.
```json
{
    "general": {
        "useRTMP": false,
        "RTMPServerURL": "rtmp://rtmp.example.com/live",
        "settingsPassword": "password",
        "speedcontrolSetRunner": true,
        "speedcontrolSetLayout": false
    },
    "obsWebsocket": {
        "address": "localhost:4444",
        "password": "password",
        "previewRefresh": 1000
    },
    "scenes": {
        "intermission": "Intermission"
    },
    "sources": {
        "player": ["P1 Browser", "P2 RTMP Feed"],
        "camCover": "Cam Cover"
    }
}
```
#### General
- `useRTMP`: Use RTMP streams instead of Twitch. Default: false
- `RTMPServerURL`: The RTMP server to pull streams from. `useRTMP` must be set to true. Default: rtmp://rtmp.example.com/live
- `settingsPassword`: The password to the [settings](https://github.com/nicnacnic/obs-control/wiki/Setup-Guide#settings) dialog. Default: password
- `speedcontrolSetRunner`: If [nodecg-speedcontrol](https://github.com/speedcontrol/nodecg-speedcontrol) is installed, automatically set the runner. Default: false
- `speedcontrolSetLayout`: If [nodecg-speedcontrol](https://github.com/speedcontrol/nodecg-speedcontrol) is installed, automatically set the layout. Default: false

If using [nodecg-speedcontrol](https://github.com/speedcontrol/nodecg-speedcontrol), please check out [Using Speedcontrol Integration](https://github.com/nicnacnic/obs-control/wiki/Setup-Guide#using-speedcontrol-integration) for bundle requirements and more information. **Do not enable these options if nodecg-speedcontrol is not installed, it will crash NodeCG!**

#### OBS Websocket
- `address`: The address of your OBS Websocket instance. Use `localhost:4444` if running OBS on the same computer, or `<public_ip>:4444` if running on a different computer. Default: localhost:4444
- `password`: The password for your OBS Websocket instance. Highly recommended. Default: password
- `previewRefresh`: The time (in milliseconds) it takes to refresh the previews in the dashboard. Lower values are more performance intensive. Default: 1000

#### Scenes
- `intermission`: The specified scene name for intermission. Default: Intermission

#### Sources
- `player`: An array of player source names. They can be either browser or media sources. Default: ["P1 Browser", "P2 RTMP Feed"]

## Auto Record
Auto Record automatically manages your OBS recordings based on the current scene. When this feature is enabled, OBS will not record when on the specified scene, but will record when on any other scene. There is no longer a need to manually start/stop a recording, or splitting a 12-hour long recording in Premiere Pro.

It also includes an Emergency Transition button, which automatically switches the program to the Intermission scene while continuing the recording, in case a problem pops up and you want the recording to continue. If using Auto Record, it is a good idea to urge your restreamers to use this button if you need to unexpectedly switch to intermission in the middle of a run.

You can enable Auto Record in the [settings](https://github.com/nicnacnic/obs-control/wiki/Setup-Guide#settings) dialog. The specified scene to stop recording can be set in the config file, set `intermission` to your specified scene name. You can check the current state of Auto Record in the stats menu.

## Settings
This bundle allows certain critical options to be protected behind a password. This includes:
- Start/Stop Streaming
- Start/Stop Recording
- Toggle Auto Record
- Reauthenticate Websocket

To set the password, change `settingsPassword` in the config to your desired password. The default is password. The dialog can be accessed by clicking the settings button located in the stats panel.

## Using Speedcontrol Integration
**Please make sure you have [nodecg-speedcontrol](https://github.com/speedcontrol/nodecg-speedcontrol) installed! Enabling these features without the bundle installed will crash NodeCG!**

### Set Runner
When this is set to true in the config, the bundle will automatically pull the runner's Twitch/stream key from nodecg-speedcontrol and load their stream. Data is pulled from the player's Twitch field in the nodecg-speedcontrol bundle.

### Set Layout
When this is set to true in the config, the bundle will automatically switch to the correct scene when a run is changed. Data is pulled from a custom data field in nodecg-speedcontrol.

To enable, you need to add a couple lines to the nodecg-speedcontrol config, located in `<path_to_nodecg>/cfg/nodecg-speedcontrol.json`. Add the following lines under the `schedule` object.

```json
"customData": [{
	        "name": "Layout",
		"key": "layout",
		"ignoreMarkdown": false
		}]
```

The name can be whatever you want it to be (it will show up in the NodeCG dashboard), but make sure the key is always `layout` so the bundle can recognize the value. Here's an example on how the schedule object should look after the change.

```json
"schedule": {
	"defaultURL": "https://horaro.org/event/schedule",
	"disableSpeedrunComLookup": false,
	"customData": [{
			"name": "Layout",
			"key": "layout",
			"ignoreMarkdown": false
		}]
	},
```

Once you restart NodeCG and edit a run, a new field should appear. In that field, type the **exact** scene name as it appears in OBS that you want to change to when that run becomes active. You can always change/override this later if desired.

## Security
It is *highly* recommended to use Twitch authentication to protect your dashboard to prevent unauthorized access. This can be done via the NodeCG config file. More information can be found on [NodeCG's website](https://www.nodecg.dev/docs/security).

## User Guide
A basic user guide is provided for restreamers that outlines the basic functions of the bundle, and how to properly set up a run and use the bundle. This should be enough for new restreamers to learn the ropes. But, as this is meant as a general guide, the procedures outlined might not exactly fit for your marathon, so therefore it is recommended to write a short document that outlines your specific procedures as a compliment to the [User Guide]().