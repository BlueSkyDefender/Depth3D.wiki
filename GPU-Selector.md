## GPU Selector - the easy way to deploy Depth3D

**GPU Selector v1.3.4** is a multi-GPU game launcher for Windows and Linux/Wine that also installs and manages ReShade, Depth3D, and the Depth3D add-ons for you. If you would rather not run the ReShade setup wizard by hand for every game - or if the wizard does not work for your game at all - this is the path to take.

Download: **https://github.com/BlueSkyDefender/GPUSelector/releases** (`GPUSelectorSetup.exe` for Windows, `GPUSelector-Linux.run` for Linux)

> Windows Defender wrongly flagged v1.3.2. Use v1.3.3 or newer.
Documentation: **https://blueskydefender.github.io/GPUSelector/**
Also written up at [ReadShade](https://readshade.github.io/ReadShade/software/gpuselector/index.html).

Requirements: Windows 10 or later (x64), plus the WebView2 runtime - already present on most Windows 10/11 systems. Linux users run it under Wine: `sh GPUSelector-Linux.run`.
Author: Jose Negrete (BlueSkyDefender). License: Personal Non-Commercial (NC-ND-NR).

> To be precise: GPU Selector does not replace ReShade. It **deploys** ReShade for you through **Inject Mode**, picks the build, adds Depth3D and the add-ons, and wires up the settings that Depth3D needs - for each launch, removed again when the game closes, so nothing is left in the game folder.

***

## The short version

1. Install GPU Selector and open the **Mods** tab (press `5`).
2. On the **ReShade** card, pick a **Version** and set **Build Type** to **Full Add-on Support**.
3. Click **Download ReShade**.
4. Turn on **Inject Mode**: click the syringe button on the ReShade card. The ReShade logo turns purple.
5. On the **Depth3D** card, click **Deploy** - this installs SuperDepth3D and the **Enhanced Generic Depth (GDM)** add-on.
6. Go to the **Games** tab and start the game with **Launch** in GPU Selector (not from Steam).
7. Press **Home** and open the **Add-ons** tab - **Generic Depth Mod** should be listed.

That is it. Overwatch.fxh comes with Depth3D, so if your game has a profile it is already configured.

* **You don't need the ReShade setup wizard** (the **Launch** button on the ReShade card) for Depth3D, and you don't need **Manage Add-on Games** for GDM - it is added to every Inject Mode launch, and ReShade's built-in Generic Depth is switched off for that launch.
* **Already installed ReShade into the game with the wizard?** That is a separate ReShade and it doesn't get GDM. When you launch the game, GPU Selector asks: pick **Take Over This Launch** to use GPU Selector's ReShade with Depth3D. Yours is set aside and put back when the game closes. Leave GPU Selector open while you play.

***

## Choosing a ReShade build

The Mods tab (Tab 5) has three views. Everything below is in **Modding Utilities**, which holds the built-in cards: ReShade, Depth3D, CShade, DXVK, VKD3D-Proton, dgVoodoo2, WineD3D and Zink.

On the ReShade card you pick a **Version** (4.x through 6.x) and a **Build Type**:

<pre>
Standard             EAC / anti-cheat safe. Use this for online and multiplayer games.
                     No add-on API - so no GDM, no ShaderToggler, no REST.
Full Add-on Support  Enables the add-on API. Singleplayer only; may trigger anti-cheat
                     in multiplayer. This is what Depth3D's add-ons need.
4.9.1 Legacy         The last version before the 5.0 add-on API split. For maximum
                     compatibility with very old shader packs.
</pre>

**For Depth3D you almost always want Full Add-on Support**, since that is what unlocks the Enhanced Generic Depth add-on. Use Standard only if you are playing online and the game's policy allows ReShade at all.

> Using ReShade - especially by injection - in competitive multiplayer may violate the game's terms of service. Check the game's policy first.

Then **Download ReShade** (the installer downloads while reshade.me loads in the background, so crosire gets the AdSense revenue) and **Launch** to run the setup wizard against your game.

***

## Depth3D and the add-ons

The **Depth3D card** deploys SuperDepth3D along with `Overwatch.fxh`, so per-game depth configuration is already handled for the ~980 titles Overwatch knows about.

With a Full Add-on build, these add-ons are available through **Manage Add-ons**:

<pre>
Enhanced Generic Depth (GDM)   A superior replacement for ReShade's built-in Generic Depth.
                               Installed via the Depth3D card. See the Generic Depth Mod page.
ShaderToggler                  Toggle individual shader effects on/off with hotkeys in game.
REST API                       Exposes a REST API so external tools can drive ReShade.
GameBridge (3DGameBridge)      Talks to external 3D display software.
Xinp                           Input handling. This is what the shader's "UI Read Controller"
                               option needs to read your controller's right trigger.
Custom Add-ons                 Your own add-on DLLs. These support an optional
                               "Deploy only with Depth3D" condition, so an add-on can be set
                               to deploy only where Depth3D is actually installed.
</pre>

Each add-on has an **Uninstall** button. **Manage Add-on Games** lets you decide which add-ons are active per game rather than globally.

### The one thing that matters most

**When GDM is deployed to a game, GPU Selector automatically disables the built-in Generic Depth in `ReShade.ini`.**

This is the step people get wrong doing it by hand. Two depth-detection add-ons fighting over the same buffer is the usual cause of "I installed GDM and nothing changed." GPU Selector removes that failure mode entirely - which is the main reason to deploy Depth3D this way rather than manually.

Getting the latest GDM also gets the latest `Overwatch.fxh` and `Sentinel.fxh`, the per-game settings it reads.

### Auto depth for other shaders

With Depth3D or GDM installed, GPU Selector also helps other ReShade shaders that use depth (ambient occlusion, depth of field and so on). Before each launch it adds a few marked lines to the injector's `ReShade.fxh`:

1. **Normal or Reversed depth per game**, from the game's Overwatch.fxh profile. `RESHADE_DEPTH_INPUT_IS_REVERSED` shows **2**, which means Auto. Games with no profile keep ReShade's default, Reversed.
2. **The exact depth fit** (with GDM only), so depth lines up when a game draws into a bigger depth buffer than the screen. It only runs while ReShade's depth scale and offsets are left at their defaults.
3. **Your settings win.** Set `RESHADE_DEPTH_INPUT_IS_REVERSED` to **0** (Normal) or **1** (Reversed), or change the depth scale or offsets, and GPU Selector leaves them alone. It never writes your `ReShade.ini`.

Uninstall both Depth3D and GDM and `ReShade.fxh` goes back to stock. A `ReShade.fxh` you edited by hand is never changed.

***

## Inject Mode - when a normal install will not work

Some games block standard DLL loading. **Inject Mode** injects ReShade into the running process instead of placing DLLs in the game folder.

Toggle it with the **syringe icon** on the ReShade card. The ReShade logo turns **purple** (fuchsia on Wine/Linux) while it is active. Behind the scenes it uses `inject64.exe` or `inject32.exe`.

**Use it for:**
* UWP and Microsoft Store games, which do not allow DLL placement
* Games with file integrity checks that reject a modified DLL
* EAC-protected games - the bypass forces a direct launch instead of the Steam URL, skipping the EAC launcher chain
* Anything where a standard ReShade install just refuses to load

**Extra buttons appear on the ReShade card in Inject Mode:**
<pre>
Refresh Shader Folders   Re-extracts the ReShade DLLs and refreshes shader folder paths.
Manage Add-ons           Install or remove add-ons. Needs the Full Add-on build.
Manage Add-on Games      Choose which add-ons are enabled per game.
</pre>

**Launcher Injection Mode** is an alternative method by tjandra ([Stereo-3D/cmd_inject](https://github.com/Stereo-3D/cmd_inject)) that generates a `launcher.bat` to run the injector alongside the game. It is the default on Wine/Linux and opt-in on Windows via the Settings card, and it supports protocol-based launches (Steam, Epic, and so on).

### Quality-of-life for 3D users

* **Custom Overlay Key** - the ReShade menu defaults to `Home`, but you can bind any key with optional Ctrl/Shift/Alt. Genuinely useful on a 60% keyboard, or when you are sitting back from a 3D TV with only a controller.
* **Gamepad navigation** - automatically enabled in Inject Mode. Xbox controllers (and PS4/Switch pads via Steam Input or DS4Windows) can drive the ReShade overlay. **LB + RB + Start** opens and closes it. There is a `[?]` button with the full mapping.
* **Tutorial skip** - ReShade's first-launch tutorial popup is skipped automatically in Inject Mode.

All of these persist between restarts and are compatible with the GDM add-on.

***

## Linux / Wine

GPU Selector adapts the install automatically under Wine:

<pre>
Default            Launcher Injection Mode generates a launcher.bat to run alongside the game.
                   A proxy DLL toggle is also available.
DX9-12 & OpenGL    d3dcompiler_47=native is set in the Wine registry automatically.
                   A download and install button is in the Settings card.
Vulkan             Uses the Vulkan implicit layer system with WINEDLLOVERRIDES=vulkan-1=n to
                   load the native vulkan-1.dll. Needs VulkanRT 1.4.335+ and the native
                   vulkan-1.dll override.
</pre>

***

## What else it does

Depth3D is only one card in the Mods tab. The rest of the tool matters to 3D users more than it first looks:

<pre>
Multi-GPU forcing        Force a game onto a specific GPU - Windows GPU Preference, Vulkan
                         Config, or Monitor Switching. On a laptop or a dual-GPU desktop this
                         is often the difference between the depth buffer working and not,
                         and it is why the Depth3D docs warn about hybrid systems.
Game library             Scans Steam, Epic, GOG, EA App, Ubisoft Connect, Xbox, Battle.net,
                         Amazon Games, itch.io and Nexon Launcher. Custom games can be added.
Emulators                ROM folder scanning, per-emulator config and launch arguments.
                         Overwatch ships emulator profiles for PCSX2, CEMU, Yuzu, Ryujinx,
                         Project64, Xenia and N64 Recompiled, so these pair up directly.
Translation layers       DXVK and VKD3D-Proton (DX9-12 to Vulkan), dgVoodoo2 (legacy DirectX 1-8
                         and 3dfx Glide), WineD3D and Zink. When a game profile's banner says
                         "Needs DXVK" or "Needs DGVOODOO2", this is where you get it.
Modding Codex            A curated database of community projects - decomps, ports, remakes,
                         fixes and VR mods.
Accessibility            An OpenDyslexic font mode and high-DPI scaling support.
</pre>

***

## Removing it

Right-click a game card in the **Games** tab and choose **Uninstall ReShade**. The same right-click menu has Game Info, Launch Options, Open Game Folder, Copy Path and the Multi-Launch toggle.

***

## What v1.3.0 changed that affects Depth3D users

Two ReShade bugs are fixed in this release:

* The **Version dropdown no longer jumps back to "Nightly Build"** after downloading a version - which previously blanked the Build dropdown as a side effect, and was an easy way to end up on a Standard build when you meant to be on Full Add-on Support.
* The **Build Type selection is no longer cleared** when a restored value does not exist in the current dropdown.

The rest of v1.3.0 is a game-artwork overhaul (store-native sources instead of web guessing, per-game **Set Custom Artwork**), a rewritten Steam `appinfo.vdf` parser - which had stopped working entirely on current Steam clients - better launch-executable selection, and icon fixes for EasyAntiCheat titles like Elden Ring. Full notes are on the [Releases page](https://github.com/BlueSkyDefender/GPUSelector/releases).

***

GPU Selector · Copyright © Depth3D 2025 · Created by Jose Negrete
[Documentation](https://blueskydefender.github.io/GPUSelector/) · [Releases](https://github.com/BlueSkyDefender/GPUSelector/releases) · [Discord](https://discord.gg/KrEnCAxkwJ)
