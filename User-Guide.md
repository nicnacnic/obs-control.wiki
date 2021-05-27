## Contents
- [Preface](https://github.com/nicnacnic/obs-control/wiki/User-Guide#preface)
- [Overview](https://github.com/nicnacnic/obs-control/wiki/User-Guide#overview)
   - [OBS Preview/Program](https://github.com/nicnacnic/obs-control/wiki/User-Guide#obs-previewprogram)
   - [Run Player](https://github.com/nicnacnic/obs-control/wiki/User-Guide#run-player)
   - [Timer](https://github.com/nicnacnic/obs-control/wiki/User-Guide#timer)
   - [Scene Control](https://github.com/nicnacnic/obs-control/wiki/User-Guide#scene-control)
   - [Twitch Control](https://github.com/nicnacnic/obs-control/wiki/User-Guide#twitch-control)
   - [Stats](https://github.com/nicnacnic/obs-control/wiki/User-Guide#stats)
   - [Audio](https://github.com/nicnacnic/obs-control/wiki/User-Guide#audio)
- [Features](https://github.com/nicnacnic/obs-control/wiki/User-Guide#features)
   - [Auto Record](https://github.com/nicnacnic/obs-control/wiki/User-Guide#auto-record)
   - [Emergency Transition](https://github.com/nicnacnic/obs-control/wiki/User-Guide#emergency-transition)
   - [Manage Players and Layouts](https://github.com/nicnacnic/obs-control/wiki/User-Guide#manage-players-and-layouts)
- [Tutorial](https://github.com/nicnacnic/obs-control/wiki/User-Guide#tutorial)
   - [Ending A Run](https://github.com/nicnacnic/obs-control/wiki/User-Guide#ending-a-run)
   - [Setting Up A Run](https://github.com/nicnacnic/obs-control/wiki/User-Guide#setting-up-a-run)
   - [During A Run](https://github.com/nicnacnic/obs-control/wiki/User-Guide#during-a-run)
- [Troubleshooting](https://github.com/nicnacnic/obs-control/wiki/User-Guide#troubleshooting)

## Preface
*Note: This guide is meant for complete beginners, if you've used OBS and NodeCG in the past everything should be self-explanatory.*

Congratulations on being selected as a restreamer! Your job consists of managing the ins and outs of the stream, maintaining the best quality possible and fixing issues if they arise. Your duties include choosing the appropriate layout for the game/runner, resetting the timer, changing the active game, setting the audio levels, and monitoring the stream. If you come across any bugs or issues with the dashboard itself (not the stream!), please let your marathon organizers know, and if they can't solve the problem, open an issue in the [issue tracker](https://github.com/nicnacnic/obs-control/issues).

This is only a general overview of the dashboard, your marathon might have different procedures than what's listed here. Please check with your organizers, most likely they have a document complimenting this guide on their specific procedures.

## Overview
Visit the link given to you by your marathon organizers. When prompted, either sign in with Twitch or enter the username/password given to you. When first opening the dashboard, it will be a complicated mess and look something like this.

<p align="center">
<img src="https://i.imgur.com/u4bWAQE.png" width="800">
</p>

Seems complicated? It's really not. You'll get to know what each panel does in a second! For now, it's a good idea to move the panels to keep everything organized. You can do this by clicking and dragging on the top part of the panel. Try moving your panels so they look like this. If you're having trouble seeing all the panels, you can zoom in/out by using `Ctrl +` or `Ctrl -`.

<p align="center">
<img src="https://i.imgur.com/xekpL40.png" width="800">
</p>

Now that we've got everything organized, let's familiarize ourselves with the various panels. 

#### OBS Preview/Program
This shows a live feed of OBS. The left side is the preview, it is **not LIVE**, therefore you can change the scene and runner info without the audience noticing. The right side is the program, this is what the audience is currently seeing on-stream. Also present are the streaming/recording indicators at the top, and the two transition buttons.

#### Run Player
The Run Player shows a list of all runs in the schedule. The only thing that you need to know is the second button to the top, that plays the next run in the list. If you expand any item in the list, it will show more information, like the players, category, estimate... You can also jump to a specific run by expanding it and pressing the play button.

#### Timer
This should be pretty self-explanatory. You can start the timer by pressing the play button on the left, finish it with the stop button in the middle, and reset it with the reset button. You can also manually change the time by pausing it, entering a number, then pressing enter.

#### Scene Control
With this panel, you can control the preview scene and the runner feeds. Select a scene from the dropdown, enter the runner's Twitch username/RTMP stream key, change the quality, and press the checkmark to set everything! The refresh button is used to refresh each Twitch feed if the unexpectedly cut out.

#### Twitch Control
Normally this is not used, but it shows the current stream title as well as the game. You can change the stream title and game if it is incorrect here. You can also run commercials, but please don't do that during runs!

#### Stats
This shows all the data collected from OBS. It's really only used to monitor the stream during the run. What you want to look out for is a high percentage of dropped/missed/skipped frames (5.0%+) before alerting your marathon organizers. You can also change the advanced stream settings through the menu if you have the password.

#### Audio
Finally, we have the audio control panel. This is pretty much a full OBS audio mixer, where you can change the volume, mute, or set a sync offset for a audio source. It also shows the current audio level in dB!

## Features
The dashboard provides many features to make your job easier! Here's a small selection of what the dashboard has to offer. For more information please contact your marathon organizers.

### Auto Record
This feature makes it easier for organizers to post their marathon VOD's to YouTube, by automatically stopping the recording while on the intermission scene, and starting it again when a run starts. To check if Auto Record is on, look at the bottom of the stats display.

There is nothing special you have to do, this feature kicks in automatically if enabled. Just transition as normal. You can always check the current recording status by looking at the indicator above the transition button.

Additionally, if Auto Record is on, and the [Emergency Transition](https://github.com/nicnacnic/obs-control/wiki/User-Guide#emergency-transition) button is pressed, the dashboard will automatically continue the recording for later analysis. Therefore it it highly recommended to use the Emergency Transition button in case of a problem instead of switching the scene manually.

### Emergency Transition
If there's ever a problem with a runner live-on-the-air, and you need to switch back to intermission, this is the button to press. It will automatically switch to intermission and transition the scene, without you having to do it manually. It will also continue the recording if [Auto Record](https://github.com/nicnacnic/obs-control/wiki/User-Guide#auto-record) is active. Note that it will NOT stop the timer, you still need to do that manually.

Once you've pressed this button, the button will be disabled. When you've solved the problem, you'll need to manually select the game layout and switch back using the regular transition buttons, at that point the Emergency Transition button will become available once again.

It is highly recommended that you use this button in case of a problem, instead of switching manually. For one, it's much faster, and also keeps the recording alive if Auto Record is active.

### Manage Players and Layouts
If enabled, the dashboard can automatically set the player's stream and switch to the correct layout. Of course, if there's an issue the player's stream and scene can be manually overridden.

## Tutorial
This simple tutorial covers the basics on ending runs, setting up runs, and what to do during runs. As a reminder, your marathon might have different procedures than what's listed here. Please check with your organizers, most likely they have a document complimenting this guide on their specific procedures.

### Ending A Run
Once you login to the dashboard, you'll typically see the run playing out in the program window with the correct run selected in the run player and the timer running.

<p align="center">
<img src="https://i.imgur.com/bmmofsX.png" width="800">
</p>

The first thing you’re going to be asked to do is to end the current run. You should be ready at any time to stop the timer when the previous run ends. When the runner says “TIME!”, press the stop button in the timer panel. This should stop the timer.

<p align="center">
<img src="https://i.imgur.com/N1LZMCd.png" width="800">
</p>

If the intermission scene isn't already showing in the preview window, select it in the scenes panel. Once the runners and host are done talking, hit the transition button located between the preview and program windows. This should move the intermission scene to the program window. The transition will not show, but you'll know when it works when the transition button becomes disabled. If [Auto Record](https://github.com/nicnacnic/obs-control/wiki/User-Guide#auto-record) is on, the recording should stop at this point.

<p align="center">
<img src="https://i.imgur.com/ERcZ0JP.png" width="800">
</p>

Once the transition has finished and the button has become enabled again, you can unmute your mic, and let the host and runners know that they are off the air. At this point, it is now safe for the runner to end their stream, and for the hosts/commentators to disconnect from the Discord call.

### Setting Up A Run
Once you have transitioned to intermission, you can start preparing for the next run. Play the next run by pressing the `Play Next Run` button in the run control panel. This should reset the timer to zero, and change the next run in both the preview and program windows. The layout and runner's names/stream keys might be set automatically if the organizers enabled those feature.

<p align="center">
<img src="https://i.imgur.com/CWLhxPb.png" width="800">
</p>

Next, enter the runner’s Twitch name or RTMP stream key in the scene control panel. If there is only one runner, leave the other three text fields blank. If there are multiple runners, such as in a race, enter all the runner’s names/stream keys in the text fields. Normally, you'll want to leave the quality on `Auto`, but if there are quality issues you can override the quality. If the run is a race, it's recommended to set the quality to `720p` or `480p` to save bandwidth. Once everything is set, press the `Update` button and the runners Twitch feed should be loaded in the preview window.

If Twitch says `The broadcaster has indicated that this channel is intended for mature audiences`, you’ll need to ask the runner to disable the mature content setting in their Twitch dashboard. It can be found in `Dashboard > Preferences > Channel`. If there is an ad, let it play before continuing.

<p align="center">
<img src="https://i.imgur.com/WvJnTQc.png" width="800">
</p>

Finally, select the appropriate layout in the scenes control panel, as given to you by the setup person. Make sure the crops in the preview window are correct, the setup person should have already checked this. If you need to crop a source, go to the `Crop Streams` tab, select the source, and enter your crops.

<p align="center">
<img src="https://i.imgur.com/tuvLULY.png" width="800">
</p>

<p align="center">
<img src="https://i.imgur.com/Rnuckya.png" width="800">
</p>

Before you transition over to the run, make sure everything looks right in the preview window. If there are any issues, now is the time to fix them! If you run into a problem that you can't solve on your own, contact the organizers of your marathon.

Now, you can just wait for the host, runners and commentators to get ready. When everyone is ready, give a 3, 2, 1 countdown, then press the `Transition` button. This should move the scene to the program window, with a short transition in between. Make sure to mute yourself on Discord, so you're not heard on the stream!

<p align="center">
<img src="https://i.imgur.com/BXaYbS0.png" width="800">
</p>

Be prepared to start the timer when the runner or host gives a countdown. You can do that by pressing the `Play` button in the timer panel.

<p align="center">
<img src="https://i.imgur.com/SZ1z9Pl.png" width="800">
</p>

And now you're all set! Hopefully the runs goes smoothly so you don't have to intervene, but make sure you pay attention just in case.

### During A Run
During a run, you shouldn't have to do much, but be on alert just in case something goes wrong. Pay attention to the stats panel at the bottom, if there's an excessive amount of dropped/missed/skipped frames (5.0%+) or the stream goes offline, it's probably a good idea to let the organizers know so they can sort it out.

If someone's audio is too loud or too quiet, for example if the hosts are inaudible, use the audio mixer to adjust the audio levels accordingly. During races you can also switch the game audio source here.

Remember, if there's a problem that requires you to go back to intermission, it is highly recommended that you use the [Emergency Transition]((https://github.com/nicnacnic/obs-control/wiki/User-Guide#emergency-transition) button instead of switching the scene manually.

## Troubleshooting

### The dashboard doesn't load!
Give the dashboard a couple seconds to load, there's a lot of assets and code that needs to be loaded in for everything to work properly.

### The Twitch/RTMP feed is blank!
Please make sure you entered the channel name/stream key correctly, and pressed the `Update` button.

### The runner’s stream went blank!
First thing’s first, transition back to the intermission scene. Make sure to pause the timer as well! Then, unmute yourself in Discord and stop the run. Most likely it’s not the runner’s fault on this one, it’s probably a network error. To reload everybody's streams, just press the `Refresh` button in the scene control panel. If the stream comes back up, great! Make sure the runner and host are ready, then transition back to the correct scene. Resume the timer after the countdown.

### The runner’s stream quality is bad!
If using Twitch, the issue is most likely not the runner’s stream, but a Twitch auto-quality problem. Because of a Twitch limitation, if the quality settings on the dashboard are above the stream's max quality, it will default to 360p. For example, if you selected 720p60, but the stream is only in 720p, Twitch will set the quality to 360p. Just lower the quality in the dashboard, or set it to `Source`.

If using RTMP, the issue is probably on the runner's side. Try refreshing the stream, otherwise contact your organizers.

### I have an issue that isn't listed here!
If you're issue isn't listed here, please let your marathon organizers know.