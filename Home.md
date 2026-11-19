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

![The edge dock with live game thumbnails](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-sidebar-dock.png)

![OBS with Showrunner's window source and Chameleon participants](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-sidebar-obs-live.png)

![Connection status and the activity log](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-sidebar-connections.png)

![A window's settings and its OBS source](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-sidebar-window.png)

![A region cropped out of a window](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-sidebar-regions.png)

![Coffee Pub Chameleon participants as OBS sources](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-sidebar-chameleon.png)

![Automations rule sets and the recording filename](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-sidebar-automations.png)

![YouTube upload settings](https://raw.githubusercontent.com/Drowbe/coffee-pub-showrunner/main/documentation/assets/showrunner-sidebar-youtube.png)

See the [repository README](https://github.com/Drowbe/coffee-pub-showrunner) for requirements and
how to get the app.
