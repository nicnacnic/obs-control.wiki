## Preface
*Note: This guide is meant for complete beginners, if you've used OBS and NodeCG in the past everything should be self-explanatory.*

Congratulations on being selected as a restreamer! Your job consists of managing the ins and outs of the stream, maintaining the best quality possible and fixing issues if they arise. Your duties include choosing the appropriate layout for the game/runner, resetting the timer, changing the active game, setting the audio levels, and monitoring the stream. If you come across any bugs or issues with the dashboard itself (not the stream!), please let your marathon organizers know, and if they can't solve the problem, open an issue in the [issue tracker](https://github.com/nicnacnic/obs-control/issues).

This is only a general overview of the dashboard, your marathon might have different procedures than what's listed here. Please check with your organizers, most likely they have a document complimenting this guide on their specific procedures.

## Overview
Visit the link given to you by your marathon organizers. Note the page might take a while to load, just let it load it, it shouldn't take more than 30s. When first opening the dashboard, it will look something like this.

<p align="center">
<img src="https://i.imgur.com/u4bWAQE.png" width="800">
</p>

Seems complicated? It's really not. The first thing you should do is reorganize the panels. This is not required but it makes the dashboard easier to use. You can do this by clicking and dragging on the light part of the panel. Below is a good example to follow.

<p align="center">
<img src="https://i.imgur.com/xekpL40.png" width="800">
</p>

- [`OBS Preview/Program`](): A live preview of OBS, with scene transition controls.
- [`Run Player`](): A list of all runs in the marathon, that controls the on-stream text.
- [`Timer`](): The timer that is shown on-stream. Control it through here.
- [`Scene Control`](): Set the current scene and the runner input.
- [`Twitch Control`](): Change the stream name and game here.
- [`Stats`](): Simple stream stats, directly from OBS.
- [`Audio`](): A list of available audio sources that can be configured.