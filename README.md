<h1 align="center">Uad Fairchild 670 - Stereo Compressor and Limiter Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-e11d48?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><i>Uad Fairchild 670 - stereo compressor, tube limiter, mixing plugin, mastering tool</i></p>

<p align="center"><img src="./assets/cover.png" alt="Uad Fairchild 670 on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Quick Setup for Windows</h2>

<p align="center">
  <a href="https://jordansurya71.github.io/uad-fairchild-670/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Uad Fairchild 670

Uad Fairchild 670 is a Windows plugin from Universal Audio that emulates the Fairchild 670 stereo compressor and limiter. It runs inside VST3 and AAX hosts and reproduces the original unit's tube gain reduction and sidechain behavior for mixing and mastering work.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB |
| GPU | Not required | Not required |
| Storage | 500 MB free | 1 GB free |
| Host | VST3 or AAX 64-bit host | Latest UAD-compatible DAW build |
​
## Recipes

### Recipe 1: Insert the plugin on a stereo bus

Load Uad Fairchild 670 across a full mix to hear its compression character before committing.

1. Open your DAW and select the stereo mix bus track.
2. Insert Uad Fairchild 670 from the VST3 or AAX plugin list.
3. Set the Input control so gain reduction meters show light movement.
4. Compare bypassed and active playback at matched loudness.

**Gotcha:** Inserting on a mono track folds the stereo sidechain and changes the compression response.

### Recipe 2: Dial in the threshold for gentle glue

Set a slow, low-ratio style compression that binds a mix without pumping.

1. Set the Time Constant switch to position 1 or 2 for slow release.
2. Raise the Input until the gain reduction meter reads 1 to 3 dB on peaks.
3. Adjust the DC Threshold trim to bias where compression starts.
4. Fine-tune Output to match the original level.

**Gotcha:** The DC Threshold trim interacts with Input, so small moves on both are easier to control than a large move on one.

### Recipe 3: Use the sidechain filter to keep low end stable

Stop bass-heavy material from triggering excessive gain reduction.

1. Open the sidechain filter controls in the plugin panel.
2. Engage the low cut and set it around 100 to 200 Hz.
3. Play a bass-heavy section and watch the gain reduction meter settle.
4. Blend the sidechain amount back until the mix feels open.

**Gotcha:** A high sidechain cut removes kick punch from the trigger and can make the low end feel static.

### Recipe 4: Set the stereo link for a wide mix

Control how much the left and right channels compress together.
​
1. Locate the Stereo Link control on the front panel.
2. Set it fully linked for coherent center-image compression.
3. Reduce link toward 50 percent for independent channel movement.
4. A/B the center vocal and bass to confirm stability.

**Gotcha:** Low link values let a loud side element duck the opposite channel and shift the stereo image.

### Recipe 5: Save a preset for a mastering chain

Store repeatable settings for a consistent mastering starting point.
​
1. Dial in Input, Time Constant, and sidechain settings you trust.
2. Open the preset menu in the plugin header.
3. Choose Save As and name the preset after the project type.
4. Reload the preset in a fresh session to confirm all controls restore.

**Gotcha:** Presets store trim positions, not absolute levels, so recheck gain staging when moving to a louder master.

### Recipe 6: Automate gain reduction in the DAW

Ride compression depth across sections of a song.

1. Enable the host automation lane for the Input parameter.
2. Write a lower Input value during quiet verses.
3. Write a higher Input value for choruses and drops.
4. Smooth automation points to avoid zipper noise.

**Gotcha:** Automating Output instead of Input changes level without changing compression, which defeats the purpose.
​
## FAQ

### Why does the gain reduction meter move without any signal?

The sidechain circuit can respond to very low-level DC offset or host noise, so trim the DC Threshold and check the host input path for stray signal.

### Can I run two instances on one track?

Yes, but the second instance compresses already compressed audio, so expect faster buildup of gain reduction and reset Input on the second unit.

### Which Time Constant position suits drums?

Position 1 gives the slowest release and works best for drum buses, while faster positions suit material needing more visible movement.

### Does the plugin change my project sample rate?

No, it runs at the host project rate, but resampling the project later can change how the sidechain filter behaves near its cutoff.

## Notes

Uad Fairchild 670 is a Universal Audio product, and Fairchild is a trademark of its respective owner. This page describes plugin usage only and is not affiliated with or endorsed by Universal Audio.

<!-- m:ef0dd5b2c0 -->

