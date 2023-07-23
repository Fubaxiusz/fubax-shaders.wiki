![Metro Exodus, with vertical FOV at 83](https://github.com/Fubaxiusz/fubax-shaders/assets/34406163/e52ef1bc-4161-41e1-b305-4bec09117726)
![Perfect Perspective shader in Metro Exodus, with vertical FOV at 83](https://github.com/Fubaxiusz/fubax-shaders/assets/34406163/275a7492-5c01-4ea0-b4bd-f7d64a321919)

*Example of Perfect Perspective at 83° vertical FOV in Metro Exodus, original on the **left**, shader on the **right**. `PANTOMORPHIC_MODE 1`, *k-horizontal* `0.5`, *k-vertical* `0.88`*

# Guide to Perfect Perspective

## How to find game FOV?

It is important to set the *Perfect Perspective* FOV value to match the one selected in-game for beautiful results. Sometimes this is a straightforward number, sometimes it can be estimated, and in extreme cases, additional software can be used to determine the in-game FOV.

### What steps I take to determine the FOV?

1. Check the game settings for an adjustable *FOV value*.
   - Usually located in the *"Game Options"* or *"Display Settings"*.
   - If it's small (60-80) it's most likely *vertical FOV*
   - If it's bigger (80-110) it's probably *horizontal FOV*
2. [PC-Gaming Wiki website](https://pcgamingwiki.com/) has game-specific information on FOV.
   - Tells the location of configuration file where you can edit the FOV.
   - You can find out there if FOV is *horizontal*/*vertical*.
3. Manually test FOV (always recommended).
   - Find out if the game FOV is *horizontal/vertical* or *4:3*, etc.
   - For a raw value, this method is prone to errors.
4. Use the [fSpy software](https://fspy.io) to determine the FOV value the hard way.
   - This is the best option if none of the above works.
   - Simply take a screenshot and open it in **fSpy** software to analyze.

### How to manually test the FOV value?

1. Look for a round object facing you:

![Round object at the center](https://github.com/Fubaxiusz/fubax-shaders/assets/34406163/c11310af-df80-4b65-af7e-3a37ed22b0fa)

2. Rotate camera so that object is in the corner:

![Round object at the corner](https://github.com/Fubaxiusz/fubax-shaders/assets/34406163/a643f258-24e3-44fb-9fb6-6e307b267492)

3. Enable *Perfect Perspective* and set all ***k*** values to `0.5`:

![Round object perfectly round](https://github.com/Fubaxiusz/fubax-shaders/assets/34406163/8c2433e0-e4b7-469e-92fc-e9daadbef9ca)

4. The object should be exactly round.
   - If its squeezed too much, try changing FOV type to *horizontal/diagonal*.
   - If its elongated too much, try changing FOV type to *vertical/4:3*.
   - Tilt your head to see better.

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