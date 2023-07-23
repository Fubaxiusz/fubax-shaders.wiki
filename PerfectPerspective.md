![Metro Exodus, with vertical FOV at 83](https://github.com/Fubaxiusz/fubax-shaders/assets/34406163/91066ccf-f5d2-470a-a570-34e325d08e13)
![Perfect Perspective shader in Metro Exodus, with vertical FOV at 83](https://github.com/Fubaxiusz/fubax-shaders/assets/34406163/07371ce3-354a-4aed-b1b6-3e151d20d240)

*Example of Perfect Perspective at 83° vertical FOV in Metro Exodus, shader on the **right**, original on the **left**. `PANTOMORPHIC_MODE 1`, *k-horizontal* `0.5`, *k-vertical* `0.88`*

# Guide to Perfect Perspective

## Finding in-game FoV (field of view)

It is important to set the *Perfect Perspective* FOV value to match the one selected in-game. Sometimes this is a straightforward number, sometimes it can be estimated, and in extreme cases, additional software can be used to determine the in-game FOV.

### Here are some steps you can take to determine the FOV

1. Check the game settings for an adjustable *FOV value*.
   - Usually located in the *"Game Options"* or *"Display Settings"*.
2. Look for [PC-Gaming Wiki website](https://pcgamingwiki.com/) game-specific information on FOV.
   - This can be useful to find the configuration file where you can edit the FOV.
   - A good resource for finding out if the FOV is *horizontal*/*vertical*.
3. Manually test FOV.
   - Find out if the game FOV is *horizontal/vertical* or *4:3*, etc.
   - For a raw value, this method is prone to errors.
4. Use the [fSpy software](https://fspy.io) to determine the FOV value.
   - This is the best option if none of the above works.
   - Simply take a screenshot and open it in fSpy software to analyze.

### Manually testing for the FOV value

*To be added*

### Using fSpy to find the FOV

The **fSpy** is a great tool for finding an unknown FOV, but it will only provide an approximate value, like `65.125 vertical` and `97.251 horizontal` which likely means the real game FOV is 65° vertical.

You can [download the fSpy software here](https://github.com/stuffmatic/fSpy/releases/latest).

## Presets

Here are some generic presets for games.

+ Manual FOV testing, set all *k* values to `0.5`.
+ Racing  `PANTOMORPHIC_MODE 2`; *k-top* `0.5`; *k-horizontal* `-0.5`; *k-bottom* `0.0`;
+ First-person perspective (FPP)  `PANTOMORPHIC_MODE 1`; *k-horizontal* `0.5`; *k-vertical* `0.88`;

## Undistort UI

You may have noticed that Perfect Perspective also affects the UI, like the mini-map, health bar, etc. With the add-on [**ReshadeEffectShaderToggler**](https://github.com/4lex4nder/ReshadeEffectShaderToggler) by [4lex4nder](https://github.com/4lex4nder), you can render the distortion shader beneath the UI and other game elements.

1. Download ReShade with full add-on support from [https://reshade.me/](https://reshade.me/#download)
2. Install ReShade with full add-on support.
3. Download the [**ReshadeEffectShaderToggler.addon**](github.com/4lex4nder/ReshadeEffectShaderToggler/releases/latest)
4. Copy the **ReshadeEffectShaderToggler.addon** to the game folder where ReShade is installed.
5. Launch the game and open ReShade UI, move the UI window somewhere to the right.
6. Enable *Perfect Perspective*.
7. In the *Add-ons* tab, select *Reshade Effect Shader Toggler* > *List of Toggle Groups* > **New**.
8. Tick the **Active** checkbox.
9. Click **Change effects** and select *PerfectPerspective* from the list.
10. Click **Done** in the *Add-ons* tab.
11. To render the shader under the UI, click on the **Change shaders** button.
12. Hit **1** on the numpad until the UI is undistorted and the game is distorted.
13. When done, hit **3** on the numpad to set things as they are.
14. Then click **Done** in the Add-ons tab and click **Save all Toggle Groups** so the settings will persist on the next launch.

### Lens-matching distortion

*To be added*

### Sharpening the image

*To be added*