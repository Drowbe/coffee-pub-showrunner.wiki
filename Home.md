# Coffee Pub Showrunner

**Audience:** anyone deciding whether to install Coffee Pub Showrunner, or looking for where to read
more about it.

![Coffee Pub Showrunner](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/app-icon.png)

The production side of the Coffee Pub suite: a standalone macOS and Windows app that wraps any
web page in a fixed-size Chromium window so OBS can capture it as its own source, and keeps that
OBS source cropped, pointed and in sync. It's optimized for running FoundryVTT sessions but not
exclusive to Foundry -- it works with any web-based experience. It signs in to Coffee Pub Chameleon
to publish each player at the table as their own OBS source, and it runs a small local HTTPS
server so a Foundry module -- Coffee Pub Herald first -- can trigger an OBS action (switch scene,
show or hide a source, start or stop recording or streaming) when something happens in the game.

OBS window-capture source management on Windows is built but not yet confirmed on real Windows
hardware; see [Known issues](known-issues).

- [Getting started](userguide-getting-started) -- the first five minutes.
- [Settings, windows and the edge dock](userguide-settings) -- adding windows,
  the edge dock, keyboard shortcuts, Retina displays.
- [Windows and regions as OBS sources](userguide-obs) -- connecting to OBS, the
  whole-window source, and cropping part of a window into its own source.
- [Coffee Pub Chameleon in OBS](userguide-chameleon) -- publishing the party as OBS
  sources.
- [Configuration file reference](userguide-configuration) -- the config.json
  shape, field by field.
- [Automations API](api-automations) -- let a Foundry module drive OBS through Showrunner.
- [Automations architecture](architecture-automations) -- how the Automations
  feature is built and why.
- [Design tokens](design-tokens) and [Design components](design-components)
  -- the control panel's own colors, layout tokens, and reusable UI patterns.

## Screenshots

![Profiles: a saved setup for each kind of recording](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-profiles.png)

![OBS follows the profile: an OBS profile and scene collection for each Showrunner profile](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-obs-profile.png)

![Chameleon: each person's Participant and Character grouped in one box](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-chameleon.png)

![Audio: Calibrate and Auto level bring everyone to one target level](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-audio.png)

![Automations: rule sets that run a numbered sequence when an event arrives](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-automations.png)

![YouTube: connect once, then upload the recording from a rule set](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-youtube.png)

![A window: a game page captured by OBS as its own source](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-window.png)

![Status: every connection and what Showrunner just did](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-status.png)

![OBS with the Showrunner window source and the Chameleon participants live](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-obs-live.png)

![The edge dock with live thumbnails](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-dock.png)

See the [repository README](https://github.com/Drowbe/coffee-pub-showrunner) for requirements and
how to get the app.
