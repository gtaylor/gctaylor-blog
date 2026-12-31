---
author: Greg Taylor
pubDatetime: 2026-12-31T11:51:28-08:00
modDatetime:
title: UI and cursor scaling for Steam on Pop!_OS 24.04
slug: steam-pop-os-24-04-scaling
featured: false
draft: false
tags: ["Gaming", "How To"]
description: How to fix UI and cursor HiDPI scaling for Steam on Pop!_OS 24.04.
---

If you've installed Steam on [Pop!\_OS 24.04](https://system76.com/pop) and the UI and cursor are tiny on your HiDPI monitor, here are the knobs to turn to fix that:

Edit or create `~/.Xresources` and include something like the following:

```
Xft.dpi: 144
Xcursor.theme: Cosmic
Xcursor.size: 48
``` 

Then reload the configs:

```
xrdb -merge ~/.Xresources
```

After that, fully exit Steam (don't just minimize it to your tray) and re-launch.

You may need to further adjust these values but should now see better scaling and a Cosmic-themed cursor. These values will also apply to any other X11 apps you run.

