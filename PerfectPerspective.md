# Guide on Perfect Perspective

## Finding in-game FoV (field of view)

It is important to set the *Perfect Perspective* FOV value exactly to the one selected in-game. Sometimes it's straight forward number, sometimes it can be guessed and in extreme case, additional software can be used to determine in-game FOV.

### Here are some actions you can take, to get the FOV

1. Check the game settings for adjustable *FOV value*
   - Usually located in the *"Game Options"* or *"Display Settings"*.
2. Look for [PC-Gaming Wiki website](https://pcgamingwiki.com/) game-specific information on FOV
   - This can be useful to find the configuration file to edit the FOV.
   - Good resource to find out if FOV is *hor*/*vertical*.
3. Manually test FOV
   - Find out if the game FOV is *hor/vertical* or *4:3*, etc.
   - For a raw value it's prone to errors.
4. Additionally use [fSpy software](https://fspy.io) to determine FOV value
   - This is the best option if none of the above works.
   - Simply take a screen-shot and open it in fSpy software to analyze.

### Manually testing for the FOV value



### Using fSpy to find FOV

The **fSpy** will give only approximate FOV value, like `65.125 vertical` and `97.251 horizontal` which likely means the real game FOV is 65° vertical.

You can [download the fSpy software here](https://github.com/stuffmatic/fSpy/releases/latest).

## Distortion settings

Use the distortion settings sliders to adjust the amount of distortion explicitly. The FOV value should always match the game-FOV.

### Presets

+ Manual FOV testing, set all *k* `0.5`
+ Racing  `PANTOMORPHIC_MODE 2`; *k-top* `0.5`; *k-horizontal* `-0.5`; *k-bottom* `0.0`;
+ FPP  `PANTOMORPHIC_MODE 1`; *k-horizontal* `0.5`; *k-vertical* `0.88`;