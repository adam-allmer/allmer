---
title: "Smart speaker"
layout: doc
publish: 2024-04-16
lastUpdated: 2024-02-29
description: "Setting up a raspberry pi as a smart speaker."
tags:
  - blog
  - template
  - markdown
  - frontmatter
  - jekyll
  - liquid
  - yaml
  - html
  - css
  - javascript
  - web
  - development
  - design
  - engineering
author: Adam Allmer
readTime: 1
excerpt: "This is the template page for the blog."
aside: false
outline: false
category: default
coverImage: "/assets/images/cover.jpg"
next: false
---




# Setting up a Raspberry Pi as a Digital Speaker

So I scored a set of PA speakers from work, for free! I went and bought a powered mixer and had my guitar and mics plugged in. But it was time to set it up to just jam to music. With the many raspberry pis I've gotten through my ebay addications, it was time I set up a music player hooked to the mixer.

I think the biggest requirement for a feature was to have spotify connect. I knew it would be possible somehow as I seen it as an option in my home assistant setup. Why wouldn't I want to be able to have a huge collection of music avaiable to play on my speakers without having to store any of it? Why wouldn't I want to be able to ccontrol this from just about anywhere I can bring my phone?

At first I test our Volumio on my raspberry 3b. It worked, but it had a paid tier for some of the options I wanted. 

I then tried out piCorePlayer. Between the two, I found volumio wayyy faster


I bought some cpacative touchscreen off of ebay: https://www.youtube.com/watch?v=OSN4XabOAOM&t=12s

I had to update the config.txt file with:

```
max_usb_current=1
hdmi_force_hotplug=1
config_hdmi_boost=7
hdmi_group=2
hdmi_mode=1
hdmi_mode=87
hdmi_drive=1
display_rotate=0
hdmi_cvt 1024 600 60 6 0 0 0
```
I also had to load the nano.tcz so I could add the following:

```
$ sudo nano /mnt/mmcblk0p2/tce/jivelite.sh

#!/bin/sh
# Disable mouse pointer
export JIVE_NOCURSOR=1
# Set touch calibration file
TSLIB_CALIBFILE=/usr/local/etc/pointercal
# Jivelite interface framerate
export JIVE_FRAMERATE=22
# Set Touch input device
export TSLIB_TSDEVICE=/dev/input/event0 # This might be event1 in some cases
export SDL_MOUSEDRV=TSLIB
# Define custom Skin size
export JL_SCREEN_WIDTH=1024
export JL_SCREEN_HEIGHT=600
# Set custom screen resolution
/usr/sbin/fbset -xres 1024 -yres 600
# Run Jivelite
while true; do
	/opt/jivelite/bin/jivelite >> /var/log/jivelite.log 2>&1
	sleep 3
done

$ sudo chmod +x /mnt/mmcblk0p2/tce/jivelite.sh

```

and then set the Jivelite to not autboot in the tweaks settings of picoreplayer





