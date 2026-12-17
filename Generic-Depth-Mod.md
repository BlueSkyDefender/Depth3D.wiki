## Generic Depth Mod (GDM)

**Enhanced automatic depth buffer detection for SuperDepth3D.**

The Generic Depth Mod is a ReShade **add-on** - not a shader. It is a modification of ReShade's own depth buffer detection add-on ([Example 09-depth](https://github.com/crosire/reshade/tree/main/examples/09-depth) by Patrick Mours, BSD-3-Clause) that picks the right depth buffer far more reliably, and then hands SuperDepth3D the **exact numbers** it needs instead of leaving the shader to guess them.

**Current version: v29**, for SuperDepth3D v6.1.2.

**Where to get it:** only through [GPU Selector](GPU-Selector). Deploy it from the Depth3D card, and press **Get Latest Enhanced Generic Depth** to update it. There is no public download page for it.

***

## What it fixes

Without the add-on the shader has to infer two things from the picture itself, and both guesses can be wrong:

**1. Where the game actually rendered inside the depth texture.**
Engines pad the depth allocation. Unreal is the usual offender - *Moss* renders a 2560x1440 scene into a 2560x1536 depth texture and leaves dead rows at the bottom. Upscalers make it worse: *Pools* on FSR3 renders 1600x900, 1312x738 or 880x496 into a 2560x1440 texture depending on the quality setting. The shader's Letter Box Detection and Auto Scaler try to find that sub-rect by looking at the content. GDM just tells it.

**2. Which pixels are the weapon hand.**
Traditionally the weapon hand is separated out of the shared depth buffer with a hand-tuned **CutOff Point** in the Weapon Hand Adjust section - one number per game, found by trial and error. GDM can supply a **separate depth buffer** that only contains the first-person hand, so no cutoff tuning is needed at all.

**3. Per game settings, done for you.**
Some games need the add-on set up a certain way. Those settings ship with the shaders in **Sentinel.fxh**, and the add-on applies them by itself. See [Sentinel profiles](#sentinel-profiles) below.

***

## What's new in v29

* **MSAA depth in DX11.** **Targets the multisampled buffer if it is available** now works in DX11 too. Games that draw the whole scene into a multisampled (MSAA) depth buffer now give the full depth, like *Last Labyrinth*, where the NPC hair was missing. The add-on reads the buffer with one small pass at the end of the frame, so the cost is low.
* **ReShade 6.9.** The add-on's settings were missing in ReShade 6.9. They show again.
* **Index clear operations starting with the last one**, under the clear list. It counts the picked clear from the end, for games where the number of clears changes. From crosire's newest ReShade depth add-on.
* Less work per frame in the buffer tracking, also from crosire's newest depth add-on.

**Update of 16 Dec** (still named v29, press **Get Latest Enhanced Generic Depth** in GPU Selector to get it):

* **MSAA depth in Vulkan.** **Targets the multisampled buffer if it is available** now also works in Vulkan games where ReShade cannot read the MSAA depth on its own, like *Call of Duty 2* through DXVK. Turn it on and restart the game.
* Fixed a crash after loading screens in DX9, DX10, DX11 and OpenGL games.
* Fixed the depth kept during loading screens in DX12 and Vulkan games.
* The values to avoid in the filter are now kept after a restart.
* Fixes for the DX9 replay depth, the MSAA copies and the buffer list, found in a full check of the add-on.

## What's new in v28

* **Share the fit with every shader** (Depth Buffer Fit). Every shader gets depth that is already fitted to the part of the screen the game draws, so shader packs that do not use ReShade.fxh get the right depth too. Works in DX10, DX11, DX12 and Vulkan. Shader devs can check `GDM_DEPTH_PREFIT`.
* **Mesh shader draws** are counted in the buffer list, like indirect draws.
* **Auto (hand before clear)** in **Weapon hand (WDEPTH) detection**, for games that draw the weapon hand before the world's only clear.
* **GDM time per frame** under the buffer list: how long the add-on takes each frame, and how many depth copies it makes.
* Fixes from crosire's newest ReShade depth add-on.

## What's new in v27

* **RTX Remix games** are supported (Half-Life 2 RTX, Portal with RTX, Painkiller RTX and others).
* **Sentinel.ini**: your own per game settings, on top of Sentinel.fxh. See below.
* **The game workarounds are gone.** Kingdom Hearts Birth by Sleep, Dream Drop Distance, The Last of Us Part I, Banishers and The Thaumaturge now work with normal settings from their Sentinel profiles. Killing Time keeps its workaround for now.
* **New settings**, all off unless a profile turns them on:
  * **Copy only from the biggest clear**: for games that clear the depth buffer many times a frame.
  * **Keep the first copy of the frame**: for games that draw their UI into the depth buffer after the 3D scene.
  * **Keep the larger view when two passes tie** (Depth Buffer Fit): stops the fit flipping between two passes of the same size.
  * **Skip square & map like buffers**: ignores square and power-of-two buffers (shadow and light maps) that are not the screen size.
* **Disable restrictions** also lets buffers the game no longer uses stay in the race. If the wrong buffer gets picked, try turning it off.

***

## Install

### The easy way - GPU Selector *(recommended)*

[GPU Selector](GPU-Selector) deploys it for you through **Inject Mode** and, critically, **switches ReShade's built-in Generic Depth off** for every launch it adds GDM to. Two depth-detection add-ons fighting over the same buffer is the single most common reason people say "I installed GDM and nothing changed", and this removes that failure mode.

1. Open the **Mods** tab (press `5`).
2. On the **ReShade** card, set **Build Type** to **Full Add-on Support**, then click **Download ReShade**.
3. Turn on **Inject Mode** (the syringe button on the ReShade card).
4. Click **Deploy** on the **Depth3D** card - the Enhanced Generic Depth (GDM) add-on is installed from here.
5. Start the game with **Launch** in GPU Selector and press **Home**. **Generic Depth Mod** is listed in the **Add-ons** tab.

GDM is added to every Inject Mode launch; you don't need **Manage Add-on Games** for it. A ReShade you installed into the game folder with the setup wizard is separate and doesn't get it - pick **Take Over This Launch** when GPU Selector asks.

### The manual way

1. Install **ReShade with full add-on support**. The add-on API is not present in the add-on-free build.
2. Get the add-on from [GPU Selector](GPU-Selector): right-click the **Enhanced Generic Depth** button and pick the download to Desktop option. Put the `.addon64` (or `.addon32` for a 32-bit game) **next to the game's .exe**, in the same folder as the ReShade DLL.
3. Launch the game. Open the ReShade menu and go to the **Add-ons** tab - **Generic Depth Mod** should be listed there with its own settings.
4. **Turn ReShade's stock Generic Depth add-on off.** GDM replaces it, and if both are running they will fight over the buffer. GPU Selector does this step for you; by hand, you have to remember it.

> The two shader-side switches below are **set by the add-on**. They are not in ReShade's Preprocessor Definitions panel any more, so there is nothing to set by hand.

***

## `GDM_DEPTH_AUTOFIT` - Exact Depth Buffer Fit

```
GDM_DEPTH_AUTOFIT 0   (the shader's default; the add-on turns it on)
```

While the add-on is present and its **Take over depth fit (exact)** switch is on (under **Depth Buffer Fit**), it feeds the shader four values:

<pre>
depth_resolution      float2   The full size of the depth texture, padding included.
depth_viewport_size   float4   XY = the origin of the rendered sub-rect inside that texture.
                               ZW = the size of that sub-rect.
depth_autofit         bool     The master on/off. Everything below is gated on this.
depth_render_size     float2   The largest viewport the add-on has seen - the real render region.
                               Only sent when the add-on's "full render region" switch is on;
                               zero otherwise, and then the back buffer is used as the reference.
</pre>

From those the shader maps the screen coordinate straight onto the rendered sub-rect. Two cases:

* **Normal case** - the rendered region *is* what the screen shows, so it stretches across the screen. One ratio covers a padded texture (Moss) and any upscaled or windowed render (Pools).
* **Letter/pillar box** - the region's *shape* does not match the render region. It sits top-aligned in the depth texture but centred on screen (*The Suffering 2*: 2560x1071 inside 2560x1440), so the shader scales from the full region and shifts by half the gap. A 2% tolerance separates a real letterbox from ordinary rounding - render resolutions land on multiples of 8 or 16, so an upscaled region is only *approximately* the screen aspect.

While Auto-Fit is active the shader deliberately **stands down** its own guesswork:

* Letter Box Detection is switched off. The letter box follows the add-on's fit instead.
* **Auto Scaler** and **Letter Box Scaler** are hidden from the menu.
* The `Upscaler Guided` / Starting Resolution rescale is skipped, so a stale value left in an old preset cannot stack on top and double-correct.
* **Auto Near Plane** leaves the empty letter box bars out of its average.

### Why it defaults to 0 and why that is safe

The shader starts with the fit off. When the add-on is loaded and its **Take over depth fit (exact)** is on, it turns `GDM_DEPTH_AUTOFIT` on in the shader for you, and off again when you switch it off. Without the add-on nothing changes. If ReShade's **"Reset all to default"** clears it, the add-on notices on the next frame and turns it back on.

### Other ReShade shaders

[GPU Selector](GPU-Selector) gives the same fit to other ReShade shaders that use depth: with GDM installed it adds it to the injector's `ReShade.fxh`. It only runs while ReShade's own depth scale and offsets are left at their defaults, so a game you scaled by hand keeps your scaling. See [Auto depth for other shaders](GPU-Selector#auto-depth-for-other-shaders).

### DX9

Auto-Fit is compiled out entirely on DirectX 9. The D3D9 `ps_3_0` uniform budget is 224 float4 constant registers and SuperDepth3D has them all spoken for; a float4 uniform needs one whole aligned register and there is not one left, so declaring `depth_viewport_size` on DX9 fails every game with `error X4509 maximum constant register index exceeded`. The add-on-fed data is not needed on DX9 anyway, so it only exists on DX10 and up, where constant buffers are large.

***

## `GDM_WEAPON_DEPTH` - Dedicated Weapon Hand Buffer

```
GDM_WEAPON_DEPTH 0   (default - legacy shared-DepthBuffer path)
GDM_WEAPON_DEPTH 1   (use the dedicated WDEPTH buffer; set by the add-on)
```

The add-on turns this on **only when it is supplying a weapon buffer for your game.** With it on, the shader allocates a second depth texture bound to the `WDEPTH` semantic and reads two more add-on uniforms:

<pre>
weapon_present    bool   The add-on has a weapon buffer for this game right now.
bufready_wdepth   bool   The WDEPTH resource is ready to sample.
WDEPTH          texture  The weapon-hand depth buffer itself.
</pre>

**How the automatic cutout works.** The WDEPTH buffer clears its background to the far plane, and the shader linearises it so 0 is near and 1 is far. The hand is therefore simply *every pixel nearer than far* - detected straight from the buffer:

<pre>
Legacy   CutOFFCal = step(DM.x, (CoP / DMA()) * 0.5)   ← needs a per-game CutOff Point
GDM      CutOFFCal = WPresentCheck ? step(WD, 0.999) : 0   ← no tuning at all
</pre>

So with `GDM_WEAPON_DEPTH 1` the **X CutOff Point** in Weapon Hand Adjust stops mattering. The other three - Precision, Tuning and Scale - still do their normal jobs on the hand once it has been isolated.

The same Auto-Fit correction is applied to WDEPTH with no extra numbers: the add-on only accepts a weapon buffer whose width, height and format match the world buffer, so the world fit is correct for the hand too.

It is off by default because it costs a texture/render-target slot, which matters on slot-limited APIs like DX9.

***

## Sentinel profiles

**Sentinel.fxh** ships with the Depth3D shaders, next to Overwatch.fxh. Overwatch tells the shader what a game needs; Sentinel tells the add-on.

1. The first time you start a game, the add-on looks up the game in Sentinel.fxh and applies its settings. You don't have to set anything.
2. It does this once per game folder. After that your own changes in the add-on's settings stay.
3. **Restore Sentinel defaults** in the add-on's settings applies the profile again.
4. Sentinel.fxh and the add-on go together: a new Sentinel.fxh can use settings only the newest add-on has.

### Sentinel.ini: your own settings

Put a **Sentinel.ini** next to Sentinel.fxh, with the same `[0xAPPID]` sections, to set a game your own way.

* **It takes over per game.** When Sentinel.ini has a section for the game, only that section is used and the game's Sentinel.fxh section is skipped. Games the ini does not list still come from Sentinel.fxh.
* Either file works on its own.
* To keep the files somewhere else, add `SentinelPath=` under `[DEPTH]` in the game's ReShade.ini. It can name a folder or either file, and a relative path starts at the game folder.
* An example Sentinel.ini, with every setting listed, is in the [Generic-Depth-Mod repository](https://github.com/BlueSkyDefender/Generic-Depth-Mod).

***

## Quick reference

| | Without GDM | With GDM |
|---|---|---|
| Depth buffer choice | ReShade Add-ons/Depth tab, by hand | Automatic, improved detection |
| Padded depth texture (Unreal) | Letter Box Detection guesses it | Exact viewport from the add-on |
| Upscaler changing render size | `Upscaler Guided` / `Auto Scaler`, by hand | Handled per frame |
| Letterboxed render | Content-based Letter Box Detection | Exact sub-rect, centred correctly |
| Weapon hand isolation | Per-game **CutOff Point**, by trial and error | Automatic from the WDEPTH buffer |
| MSAA depth | Turn MSAA off in the game | Read directly in DX11, DX12 and Vulkan; DX9 through the Replay probe |
| DX9 | - | Auto-Fit not available (register limit) |
| Per game add-on settings | By hand, every game | Applied from Sentinel.fxh, or your Sentinel.ini |

***

## Troubleshooting

**The shader banner says "Needs Mod".** That is the profile telling you this game wants an external mod or add-on - GDM is one of the things it means.

**Nothing changed after installing.** Check the Add-ons tab actually lists Generic Depth Mod. Check ReShade is the add-on-enabled build. **Check the stock Generic Depth add-on is off** - this is the usual culprit, and deploying through [GPU Selector](GPU-Selector) handles it automatically.

**The image drifted after turning Auto-Fit on.** Clear any leftover manual correction from your preset - `Upscaler Guided`, `Upscaler Offset`, `Letter Box Scaler`, and anything in Reposition Depth. Auto-Fit already accounts for what those were compensating for, and the shader only auto-disables the ones it knows about.

**Weapon hand looks wrong.** The add-on's weapon buffer does not fit that game. In the add-on's **Generic Weapon Depth** settings, set **Weapon hand (WDEPTH) detection** to **Off**, and use the normal CutOff Point workflow.

**The wrong depth buffer gets picked.** If **Disable restrictions** is on, turn it off first: it lets old buffers the game no longer uses stay in the race. Then use **Restore Sentinel defaults**, in case your settings drifted from the game's profile.

**Things are missing from the depth, like hair, in a game with MSAA on.** Turn on **Targets the multisampled buffer if it is available** in the add-on's settings (DX11, DX12 and Vulkan). On DX9 use **DX9 MSAA Depth (Replay)**. If that does not help, turn MSAA off in the game.

***

### Credits & License

Original work: [ReShade Example 09-depth](https://github.com/crosire/reshade/tree/main/examples/09-depth) by Patrick Mours, BSD-3-Clause.
Modifications by Jose Negrete (BlueSkyDefender), October 2023. Personal use is permitted; redistribution requires authorization from the author.

☕ [Buy Me a Coffee](https://buymeacoffee.com/BlueSkyDefender) &nbsp;|&nbsp; 🌐 [Depth3D.info](http://www.Depth3D.info) &nbsp;|&nbsp; [Discord](https://discord.gg/KrEnCAxkwJ)
