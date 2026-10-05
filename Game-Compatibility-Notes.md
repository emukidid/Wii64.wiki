Wii64 comes in 2 main variants, one built with glN64 and one with the Rice Video plugin.

### What's glN64?
glN64 (0.4.1) is what Wii64 uses in the "non Rice" builds. [GLideN64](https://github.com/gonetz/GLideN64) is the successor to this plugin, although it has deviated from it for better compatibility. GLideN64 mostly uses shaders to achieve much better compatibility, but this isn't something Wii64 can use since GX is a mostly fixed graphics pipeline. That being said, it has been a great source for investigating how complex issues were solved and as a result of that I've been able to backport some of it back into glN64 (in GX). It has decent Framebuffer support in Wii64, with things like the CamSpy/motionblur/night vision in PD working, subscreen in Zelda working etc.

### What's Rice Video?
Rice Video (6.1.0) is what Wii64 Rice builds use. It's now maintained under [mupen64plus-video-rice](https://github.com/mupen64plus/mupen64plus-video-rice). It's faster than glN64 because of the way it "batches" geometry internally and can make some games that flicker look better because of the way it can change when a frame ready to be presented (Mario Party, Shadows of the Empire). It currently has no framebuffer support in Wii64 (see Roadmap)

### Specific game mentions
Some games work best under one plugin, or with specific settings. These games are detailed below:
| Game | Plugin | Notes |
| --- | --- | --- |
| Banjo Tooie | glN64 | Enable framebuffer textures |
| LoZ: OoT | glN64 | Enable framebuffer for sub screen capture and link portrait. Lens of Truth works on glN64. |
| LoZ: MM | glN64 | Pictograph works. Enable Framebuffer for Lens of Truth, motion blur. |
| Perfect Dark | glN64 | Enable framebuffer for CamSpy, Night Vision, Motion blur |
| Vigilante 8/2nd offence | glN64 | Enable framebuffer textures, there's a blank screen before you go in game, just press A to get through it |

Note about flickering games in Rice: Look in the RiceVideoLinux.ini in the wii64 directory and update it to have ScreenUpdateSetting=4 under the game entry you're trying to emulate. (also make an issue so I can add it to the .ini in the repo!)