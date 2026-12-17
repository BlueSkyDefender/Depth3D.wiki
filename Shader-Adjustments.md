## Depth3D Menu

<img src="https://raw.githubusercontent.com/BlueSkyDefender/Depth3D/master/.github/Depth3DMenu.png" width="562" height="720">

### In-game Menu Settings
***
The **HOME** key opens the ReShade menu on ReShade 4.0+ (Shift + F2 on the old ReShade 3.0).

**Updated for SuperDepth3D v6.1.2 / Overwatch v5.1.4.**

**New in v6.1.0 - v6.1.2:** the old ZPD Scaler levels are replaced by one **ZPD Boundary** (see Zero Parallax Distance). **Popout Target** moved to Zero Parallax Distance. Weapon Near, Min, Auto, & Trim is now **Scene Near, Min, Auto, & Trim**. **De-Artifacting** is one value. Works with ReShade 6.9 (v6.1.1).

**New in v6.0.0:** the 3D picture is now built with the new **MeshWarp3D** method. Most of the picture is moved row by row like a stretched sheet, and only the edges of objects still need the old pixel by pixel search. It needs DirectX 11 or newer; DirectX 9 and 10 keep the old way.

* **Added:** VM0 Normal, VM6 Glass, a reworked VM3 Stamped, Infill Blur, Stereo Enhance, Anaglyph Dubois Light, Menu Checkerboard (VR), UI LB Flatten, Lenticular and Holo Quilt outputs, and `Focus_Depth_Mode`.
* **Renamed:** VM0 Refined is now **VM1 Alpha**. ZPD Balance is now **Stereo Enhance** (under Depth Map).
* **Removed:** Halo Near Reduction, Edge Reduction, Performance Level, Reconstruction Size, Expand Depth, Deband Toggle, Cursor Switch, Reconstruction Mode and many fine tuning sliders. Their best values are built in.
* **VR:** the eyes were swapped before. If you turned on Swap Eyes in VR, turn it off.

A few things changed since the old version of this page, so read this first:

* **Divergence is now "Depth Adjustment"** and is a **0 - 100%** slider instead of a raw 10 - 50 value. The shader scales the real divergence to your resolution internally, so 50% means the same amount of depth at 1080p as it does at 4K.
* **"Depth Detection" is gone from the menu.** Buffer selection now lives entirely in ReShade's own **Add-ons / Depth** tab, or is handled for you by the [Generic Depth Mod add-on](Generic-Depth-Mod).
* **Overwatch.fxh now ships ~980 game profiles.** If a profile loaded for your game, the menu tells you so at the top and you should **not** touch ZPD or Depth Map options - you will fight the profile.
* Options marked **(conditional)** below only appear when a preprocessor definition, a game profile, an add-on, or a specific 3D mode enables them. If you don't see one, that is why.
* Options whose label starts with a **·dot·** (`·Like This·`) are the primary control of their section. The dot is a visual marker in the menu, not part of the name.

> Not installed yet? [GPU Selector](GPU-Selector) deploys ReShade, Depth3D and the add-ons for you, and is the easiest way in. It is also the only route that works for UWP/Microsoft Store games, EAC titles, and Wine/Linux.

**Reading the control art below:** the value shown inside each control is its **default**, and its position between the arrows shows roughly where that default sits in the range.
<pre>
-[◄0▪▪▪▪▪50▪▪▪▪100►]+    a slider or drag, from 0 to 100, default 50
-[◄▪0.5►]+ -[◄0.25▪►]+   two values in one control, X then Y
 [Off ▼]                 a dropdown, currently Off
 [ ]                     a checkbox, off by default
 [x]                     a checkbox, on by default
</pre>

***

## Depth3D Information
<pre>
Information                 [ Read Only ]           The banner at the top of the shader. It reports the shader version, the
                                                    Overwatch version, whether a game profile loaded, your detected aspect
                                                    ratio, and any warnings the profile raised. Read it before changing anything.
</pre>

Warnings you may see here, and what they mean:

<pre>
No Profile          There is no Overwatch profile for this game. Set it up by hand, or ask for a profile.
Incompatible        The game is known not to work. A game patch or an external mod may change this.
Needs Mod           The game needs an external mod or add-on - REFramework, the Generic Depth Mod, etc.
Needs DXVK          Install and use DXVK.
Needs DGVOODOO2     Install and use dgVoodoo2.
Emulator Detected   Emulators are hard to auto-detect. Extra tuning options are unlocked for you.
Check Depth/Add-on  Toggle "Copy depth buffer before clear operation" in the Depth/Add-ons tab.
Check Aspect Ratio  Check the aspect-ratio heuristics setting in the Depth/Add-ons tab.
Disable CA/MB/DoF   Chromatic Aberration, Motion Blur, Depth of Field and Grain fight this shader.
Check TAA/DLSS/FSR  You may need to toggle the game's anti-aliasing or upscaler.
Disable DRS         Turn off Dynamic Resolution Scaling.
Set Weapon          Pick a Weapon Hand Profile by hand, below.
Set FoV             Set the game's Field of View for a better result.
Net Play            Online game - you may need the Add-on version of ReShade.
</pre>

## Game Selection *(conditional)*
<pre>
·Select Game·               [Game One ▼]            Only appears when one executable ships several games (compilations,
                                                    remasters, emulator front-ends). Picks which profile to apply.
</pre>

## Divergence & Separation
<pre>
·Depth Adjustment·         -[◄0▪▪▪▪▪50▪▪▪▪100►]+    Increases the difference between the left and right images - this is your
                                                    depth amount. Deriving depth from two images is called stereopsis.
                                                    Scales to your resolution automatically. Default 50%, max 100%.
 Smart Convergence         -[◄0.0▪▪▪▪▪▪▪▪▪1.0►]+    Handles the pop-out focus distance in the distance for you.
                                                    While this is above zero, leave the base ZPD below alone.
                                                    Default is 0.0, Off.
 Perspective Slider        -[◄-100▪▪▪▪0▪▪▪▪100►]+   Moves the perspective point between the two images the shader makes.
                                                    Do NOT use this to set your IPD on an HMD. Default is Zero.
</pre>
In **Virtual Reality Mode** the Perspective Slider is replaced by:
<pre>
 IPD                       -[◄0▪▪▪▪▪▪▪▪▪▪▪100►]+    Interpupillary Distance - the distance between your eyes.
                                                    Not needed if your VR software calculates it. Default is 0.
</pre>
*(In 2D+Depth and Inficolor modes both are hidden.)*

## Zero Parallax Distance
<pre>
·Zero Parallax Distance·   -[◄0.0▪▪0.025▪▪0.250►]+  ZPD sets the base focus distance for the screen pop-out effect.
                                                    For FPS games keep this low - you don't want the gun leaving the screen.
                                                    Leave this alone if the game has a modern profile. Default 0.025.
 ZPD Boundary Detection     [BD0 Off ▼]             Treats the screen as a virtual wall and scales ZPD down when something
                                                    intrudes. [BD0 Off ▼] [BD1 Full ▼] [BD2 Narrow ▼] [BD3 Wide ▼]
                                                    [BD4 FPS Center ▼] [BD5 FPS Narrow ▼] [BD6 FPS Edge ▼] [BD7 FPS Mixed ▼]
 ZPD Boundary & Transition -[◄▪0.0▪►]+ -[◄0.25▪►]+  X is the Boundary: where the pop-out ends. 0 is the screen.
                                                    Under 0 keeps things behind the screen, over 0 lets them pop out
                                                    that far. Y is the transition time, 0 - 0.5.
                                                    Range -0.5 - 0.5. Only works while Boundary Detection is on.
                                                    Both are set by the game profile.
 Popout Target             -[◄0.0▪0.5▪▪▪1.5►]+     A target the shader tries to reach, but only while pop-out is detected.
                                                    Use it for distortion when things like weapon hands come too far out.
                                                    Range 0.0 - 1.5. Set by the game profile.
 ZPD Edge Guard             [ ]                     Screen-edge avoidance. Allows more pop-out near the edges of the screen.
</pre>

> **New in v6.1.0:** the old ZPD Scaler levels (Scaler¹ to Scaler6 and their Intrusion values) are gone. The single **ZPD Boundary** replaces them: you set where the pop-out ends and the shader holds it there. Older game profiles are converted for you.

## Occlusion Masking
<pre>
·View Mode·                 [VM1 Alpha ▼]           How the shader fills the sections that get occluded when the image is
                                                    shifted. Every mode takes fewer steps where the scene is near.
                                                    Default is Alpha.
                                                    [VM0 Normal ▼]      Alpha mixed with the mesh's rubber sheet, half near
                                                                        and a quarter far.
                                                    [VM1 Alpha ▼]       Reiteration with a refined landing (the old Refined).
                                                    [VM2 Reiteration ▼] Same as Stamped, but with breakage points.
                                                    [VM3 Stamped ▼]     The mesh's rubber sheet stamped where occlusion
                                                                        happens, hard edge, Alpha everywhere else.
                                                    [VM4 Mixed ▼]       For lots of semi-transparent things, like foliage.
                                                    [VM5 Blend ▼]       Glass near, Alpha far, blended softly between.
                                                    [VM6 Glass ▼]       The mesh's rubber sheet in the fill, Alpha everywhere
                                                                        else.
                                                    DX9 and DX10 only have Alpha, Stamped, Reiteration and Mixed.
 Halo Priority              [M1 Masked ▼]           Masks so foreground objects are prioritised and distant ones ignored.
                                                    [M0 Full ▼]   No masking, Halo Reduction over the whole image.
                                                    [M1 Masked ▼] Distant things stay sharper. (Default)
                                                    [M2 Half ▼]   Like Masked but stronger, closer to Full.
 Halo Reduction            -[◄0▪▪▪3▪▪▪▪▪9►]+       Distorts depth in some View Modes to hide or shrink the halo.
                                                    In VM0 Normal it sets how far the tuck in reaches instead.
                                                    Default is 3, Zero is Off.
 Edge Handling              [Black Edges ▼]         What fills the empty space at the screen edges.
                                                    [Mirrored Edges ▼] [Black Edges ▼] [Stretched Edges ▼]  (not on DX9/DX10)
 Infill Blur                [Off ▼]                 Softens the stretched areas that 3D leaves beside objects.
                                                    [Off ▼] [Blur ▼] [Luma Guided ▼] [Contrast Guided ▼]
                                                    [Blur Depth ▼] [Luma Guided Depth ▼] [Contrast Guided Depth ▼]
                                                    Luma Guided blurs bright areas more. Contrast Guided blurs patterns
                                                    and edges more. Depth: a near background takes half the blur.
                                                    Stamped is skipped. Reiteration and Mixed dither instead of blurring.
 Foveated Rendering         [ ]                     Lowers the quality of the infilling around the center of the image.
</pre>
</pre>

> **Also tick ReShade's own "Performance Mode" checkbox**, bottom right of the ReShade menu, once you have your 3D settings dialled in.

## Compatibility Options
<pre>
 Compatibility Power       -[◄-1.0▪▪▪0▪▪▪▪1.0►]+   Increases the sampling offset in both directions to limit artifacts.
                                                    Helps in games with TAA, XeSS, FSR or DLSS. Default Zero.
 De-Artifacting            -[◄▪▪▪▪0.125▪▪▪►]+       For when the image does not match the depth buffer. Use on fur, hair
                                                    and similar, at a cost. 0.5 is good enough in most cases.
                                                    Range -1.0 - 1.0. One value now (was two). Set by the game profile.
</pre>

## Scaling Corrections
<pre>
 Side Scaler               -[◄0.0▪▪▪▪▪▪▪▪▪1.0►]+   Shrinks the depth map in from the left and right sides. Some 16:10 games
                                                    (AC Black Flag) pull the image in from the sides while the depth buffer
                                                    stays full screen. 0.4 is the exact fit for the x0.9 squeeze.
                                                    Default and starts at 0, Off.
 Upscaler Offset           -[◄-5.0▪▪▪0▪▪▪▪5.0►]+   For a non-conforming ZBuffer position, normally 1 pixel wide. Happens
                                                    with DLSS, XeSS and FSR. Does NOT fix TAA jitter or smearing.
                                                    Default 0, Off. Max offset of 5 pixels wide.
 Upscaler Guided           -[◄▪▪0►]+ -[◄▪▪0►]+     Set this to the depth buffer's starting resolution (or your native res)
                                                    and the shader rescales automatically when it sees a change.
                                                    Default is 0 and it is Off.
 Auto Scaler                [ON ▼]                  Shifts the depth map when a slight misalignment is detected.
                                                    [Off ▼] [ON ▼]  (not on DX9)
 Letter Box Scaler          [Off ▼]                 Forces the shift when a letterbox is present. Turns itself off when no
                                                    letterbox is detected.  (conditional)
                                                    [Off ▼] [Direction X&Y ▼] [Direction X ▼] [Direction Y ▼]
</pre>

> With the [Generic Depth Mod add-on](Generic-Depth-Mod) active and **Depth Auto-Fit** on, the shader gets the exact viewport numbers from the add-on and this whole section - plus the content-based letterbox detection - stands down on purpose. A guessed correction can only fight an exact one.

## [Depth Map](Shader-DepthMap)
<pre>
·Depth Map Selection·       [DM0 Normal ▼]          zBuffer linearization. DM0 is Z-Normal, DM1 is Z-Reversed.
                                                    [DM0 Normal ▼] [DM1 Reversed ▼]
 Near Plane Adjustment     -[◄1.0▪7.5▪▪▪▪250.0►]+  Adjusts the depth map's near plane. Ignore this if a profile loaded.
                                                    Default is 7.5, step 0.125.
 Linear Offset             -[◄▪0.0►]+ -[◄▪0.0►]+   For a non-conforming ZBuffer. Rare - most games never need it.
                                                    Range -1.0 - 1.0. Default and starts at Zero, Off.
 Auto Near Plane           -[◄0.0▪0.1▪▪▪0.500►]+   Automatically adjusts the near plane to prevent excessive pop-out.
                                                    This is what fights in-game menus popping out.
                                                    Default is 0.1, Zero is Off.
 Stereo Enhance            -[◄0.0▪▪▪▪▪▪▪▪▪1.0►]+   Enhances the edges of objects and the 3D pop of the scene.
                                                    This was ZPD Balance. Set by the game profile.
 Boost Range                [Off ▼]                 Boosts detail in depth without moving the near plane much.
                                                    [Off ▼] [Offset Based ▼] [Near Plane Based X1 ▼] [X2 ▼] [X3 ▼] [X4 ▼]
 Depth Map View             [Off ▼]                 Displays the depth map, for debugging depth related issues.
                                                    [Off ▼] [Stereo Depth View ▼] [Normal Depth View ▼]
 Depth Map Flip             [ ]                     Flip the depth map if it is upside down.
</pre>

> **The old "Depth Detection" dropdown is gone.** Depth buffer selection is now done in ReShade's **Add-ons / Depth** tab, or automatically by the Generic Depth Mod add-on.

## Reposition Depth *(conditional)*
Appears when `DB_Size_Position` is on, a profile sets the size/position fix, or Letter Box Correction is compiled in.
<pre>
·Horizontal & Vertical Size Center·                 Adjust Horizontal and Vertical Resize from the Center.
                           -[◄▪1.0►]+ -[◄▪1.0►]+   Range 0.0 - 2.0. Default is 1.0.
 Horizontal & Vertical Position                     Adjust the Image Position if it's off by a bit.
                           -[◄▪0.0►]+ -[◄▪0.0►]+   Range -1.0 - 1.0. Default is Zero.
 Horizontal & Vertical Scale                        Adjust Horizontal and Vertical Resize from the Top Left.
                           -[◄▪1.0►]+ -[◄▪1.0►]+   Range 0.0 - 2.0. Default is 1.0.
 Flip Scale                 [ ]                     Flips scaling from Top-Left <-> Bottom-Right
                                                    to Bottom-Right <-> Top-Left.
 Alignment View             [ ]                     A guide to help align the Depth Buffer to the Image.
</pre>
With **Letter Box Correction** compiled in you also get:
<pre>
 Horizontal & Vertical Size Offset                  Resize offset used when a letterbox is detected.
                           -[◄▪1.0►]+ -[◄▪1.0►]+   Range 0.0 - 2.0. Default is 1.0.
 Horizontal & Vertical Position Offset              Position offset used when a letterbox is detected.
                           -[◄▪0.0►]+ -[◄▪0.0►]+   Range 0.0 - 2.0. Default is Zero.
 Letter Box Correction Toggle [x]                   Turn the correction off and on while Letter Box Detection is active.
</pre>

## Weapon Hand Adjust
<pre>
·Weapon Profiles·           [WP Off ▼]              Pick a weapon profile for your game or make your own.
                                                    [WP Off ▼] [Custom WP ▼] plus every profile Overwatch ships for the game.
 Weapon Hand Adjust        -[◄0►][◄0►][◄0►][◄0►]+  Adjust the weapon depth map for your game. Range 0.0 - 250.0.
                                                    Starts from the game's own weapon profile (used with Custom WP).
                                                    X | CutOff Point - scale the hand apart from world scale.
                                                    Y | Precision    - adjust the hand within world scale.
                                                    Z | Tuning       - fine-tune the precision above.
                                                    W | Scale        - compress or rescale the weapon.
 Scene Near, Min, Auto, & Trim                      Range 0.0 - 0.5. (Was Weapon Near, Min, Auto, & Trim.)
                       -[◄0►][◄0►][◄0►][◄0.25►]+   X | Near - only acts on a weapon that is way closer than anything else.
                                                    Y | Min  - min hand depth when looking at the world near you.
                                                    Z | Auto - auto-adjusts trimming as you look around.
                                                    W | Trim - cuts the depth-buffer location Min and Auto scale off.
 Screen Edge Adjust & Near Scale                    Screen-edge adjustment and weapon-hand scaling near the screen.
                       -[◄0►][◄0►][◄0►][◄0►]+      Range 0.0 - 1.0.
 Weapon Boundary Detection -[◄-1.0▪▪0.0▪▪▪1.0►]+   Extra boundary conditions for Weapon ZPD. Fights weapon pop-out.
</pre>

> With the [Generic Depth Mod add-on](Generic-Depth-Mod) and `GDM_WEAPON_DEPTH 1`, the **CutOff Point no longer needs tuning at all** - the hand is read from a dedicated weapon depth buffer. See the GDM page.

## Heads-Up Display *(conditional)*
Needs `HUD_MODE 1` or a profile that turns HUD handling on.
<pre>
·HUD Mode·                 -[◄▪0.0►]+ -[◄▪0.5►]+   For UI elements that are drawn into the depth buffer.
                                                    X | CutOff Point - separates world scale from the HUD, and is also
                                                    the on/off switch for HUD Mode.
                                                    Y | ZPD - pushes or pulls the HUD in or out of the screen.
                                                    Range 0.0 - 1.0. Default is float2(X 0.0, Y 0.5).
</pre>

## Stereoscopic Options
<pre>
·3D Display Modes·          [Side by Side ▼]        Stereoscopic 3D display output selection.
                                                    [Side by Side ▼] [Top and Bottom ▼] [Line Interlaced ▼]
                                                    [Column Interlaced ▼] [Checkerboard 3D ▼] [Quad Lightfield 2x2 ▼]
                                                    [Lenticular 3x3 ▼] [Holo Quilt 4x8 ▼] [Holo Quilt 5x9 ▼]
                                                    [Holo Quilt 7x7 ▼] [Holo Quilt 8x6 ▼] [Holo Quilt 11x6 ▼]
                                                    Lenticular 3x3 is 9 views for glasses free 3D screens. The Holo
                                                    Quilts are 32, 45, 49, 48 and 66 views.
 Interlace Optimization    -[◄0.0▪▪▪0.5▪▪▪1.0►]+   Reduces aliasing in Line and Column interlaced images. This has the
                                                    side effect of softening the image. Default is 0.5.
 Downscaling Support        [SR Native ▼]           Dynamic Super Resolution scaling support for Line Interlaced, Column
                                                    Interlaced and Checkerboard 3D displays. Set to your native screen
                                                    resolution A or B, with DSR Smoothing at 0%. Does not work with
                                                    hardware scaling done by VSR.  (NVIDIA only)
                                                    [SR Native ▼] [SR 2160p A ▼] [SR 2160p B ▼] [SR 1080p A ▼]
                                                    [SR 1080p B ▼] [SR 1050p A ▼] [SR 1050p B ▼] [SR 720p A ▼] [SR 720p B ▼]
 Swap Eyes                  [ ]                     L/R to R/L.
 Show Infill Mask           [ ]                     Overlays the infill blur mask in green on the 3D image, with its edge
                                                    fade, even with Infill Blur off. In Anaglyph and Inficolor, red is the
                                                    left eye's mask and blue the right eye's. Default is Off.
 Frame Packed 3D            [ ]                     Only works when Top and Bottom format is used. You must set the frame
                                                    packed format yourself since it can't be done here.  (conditional)
</pre>

### Mode-specific options *(conditional)*
The 3D Display Modes list and the options under it change with the preprocessor mode you compiled.

**Virtual Reality Mode:**
<pre>
·3D Display Modes·          [Side by Side ▼]        [Side by Side ▼] [Top and Bottom ▼] [Checkerboard 3D ▼]
 Menu Checkerboard          [x]                     Checkerboard while the ReShade menu is open. Turn it off to keep your
                                                    3D Display Mode with the menu open. Default is On.
</pre>

**Anaglyph Mode:**
<pre>
 3D Display Mode            [Anaglyph 3D Red-Cyan ▼]
                                                    [Anaglyph 3D Red-Cyan ▼] [Red-Cyan Dubois ▼] [Red-Cyan Deghosted ▼]
                                                    [Red-Cyan LCD Optimized Anaglyph ▼] [Green-Magenta ▼]
                                                    [Green-Magenta Dubois ▼] [Green-Magenta Deghosted ▼]
                                                    [Amber-Blue ColorCode ▼] [Red-Blue Optimized ▼] [Magenta-Cyan ▼]
                                                    [Amber-Blue Dubois ▼]
 Anaglyph Saturation       -[◄0.0▪▪▪0.5▪▪▪1.0►]+   Removes colour from the anaglyph image. Zero is Black & White,
                                                    One is full colour. Default is 0.5.
 Anaglyph Contrast         -[◄▪0.5►]+ -[◄▪0.5►]+   Per-eye contrast adjustment. Range 0.0 - 1.0. Default is 0.5, Off.
 Anaglyph Dubois Light      [Linear ▼]              How the Dubois modes mix the eyes. Linear is true light, Gamma is the
                                                    old way. Pick the one that ghosts less with your glasses.
                                                    [Linear ▼] [Gamma ▼]
</pre>

**Inficolor 3D Emulator:**
<pre>
 3D Display Mode            [TriOviz Inficolor 3D Emulation Alpha ▼]
                                                    [TriOviz Inficolor 3D Emulation Alpha ▼] [... Beta ▼]
 Inficolor Reduce R, G & B -[◄0.5►][◄0.5►][◄0.5►]+ Reduce or isolate any colour in the upper range in the game.
                                                    Range 0.0 - 1.0. Default is 0.5.
 Inficolor Max Depth       -[◄0.5▪▪▪▪▪▪▪▪1.0►]+    Clamps the max depth range of your scene so it's not hard on your eyes
                                                    looking off into the distance. Default is One and it's Off.
 Inficolor Focus           -[◄0.0▪▪0.5▪▪▪▪1.5►]+   Adjust until the image has as little colour fringing as possible at
                                                    the near and far range. Default is 0.5.
 Inficolor 3D Near Reduction [x]                   Inficolor 3D near depth reduction toggle.
 Inficolor Auto Focus        [ ]                   Inficolor 3D automatic focusing.
</pre>

**Focus_Depth_Mode:** the same four depth options as Inficolor, for the other 3D modes (not VR or 2D+Depth).
<pre>
 Max Depth                 -[◄0.5▪▪▪▪▪▪▪▪1.0►]+    Clamps the max depth range of your scene so it's not hard on your eyes
                                                    looking off into the distance. Default is One and it's Off.
 Focus                     -[◄0.0▪▪0.5▪▪▪▪1.5►]+   Where the depth is focused. Default is 0.5.
 3D Near Reduction          [x]                    Near depth reduction toggle.
 Auto Focus                 [ ]                    Automatic focusing.
</pre>

**EX_DLP_FS_Mode:**
<pre>
 3D Display Modes           [Side by Side ▼]        The standard list, plus [Frame Sequential ▼].
 Frame Sequential Mode      [Off ▼]                 Adds a colour code to the stereo image so a DLP projector's Auto-Mode
                                                    can enable. For 3-D Ready second-generation DLP projectors that detect
                                                    the solid colour of the last active line.
                                                    Frame Sync is not supported yet. Default is Off.
                                                    [Off ▼] [DLP Mode ▼] [Blue Line FS ▼] [Marked FS ▼]
 Frame Alternation          [ ]                     Switch used to swap from Frame Sequential to Frame Alternation.
                                                    Default is Off.
</pre>
> Frame Sequential is experimental. Run at your DLP's native 720p/1080p 120 Hz and keep a rock-steady 120 fps in game, or it will not sync.

## FPS Focus
Real-time depth reduction for aiming down sights. **This may induce eye strain, so take that as a warning.**
<pre>
·Focus Type·                [Weapon ▼]              What the reduction applies to.
                                                    [World ▼] [Weapon ▼] [Mix ▼]
 Activation Type            [Off ▼]                 How it triggers.
                                                    [Off ▼] [Press ▼] [Hold ▼] [Stencil ▼]
                                                    [Press & Stencil ▼] [Hold & Stencil ▼]
 Eye Selection              [Both ▼]                One is Right Eye only, Two is Left Eye only, Zero is Both Eyes.
                                                    [Both ▼] [Right Only ▼] [Left Only ▼]
 Weapon Reduction          -[◄0▪▪▪▪▪▪▪▪8►]+        Adjusts the weapon in world space by a current percentage.
                                                    Default is [ 0 ].
 World & Fade Options      -[◄▪0▪►]+ -[◄▪1▪►]+     X | World Reduction - decreases world depth by a percentage.
                                                    Y | Fade Speed - how fast it changes.
                                                    Range 0 - 8. Default is X[ 0 ] Y[ 1 ].
 On Boundary Activation     [ ]                     Turns on when the first boundary hit is detected from the weapon
                                                    profile above.
</pre>

## Cursor Adjustments
<pre>
·Cursor Selection·          [Off ▼]                 Choose the cursor type you like to use.
                                                    [Off ▼] [Reticle ▼] [Diamond ▼] [Dot ▼] [Cross ▼] [Cursor ▼]
 Cursor Adjustments        -[◄1►][◄0►][◄0►]+       This controls the Size & Color. Range 0 - 10.
                                                    Defaults are ( X 1, Y 0, Z 0 ).
 Cursor Lock Button Selection [Use Cursor Lock ▼]   Choose which mouse button locks the cursor.
                                                    [Use Cursor Lock ▼] [Mouse 2 ▼] [Mouse 3 ▼] [Mouse 4 ▼]
 Cursor Toggle Button Selection [Use Cursor Toggle ▼]  Choose which mouse button toggles the cursor.
                                                    [Use Cursor Toggle ▼] [Mouse 2 ▼] [Mouse 3 ▼] [Mouse 4 ▼]
 Cursor Lock                [ ]                     Screen Cursor to Screen Crosshair Lock.
 Cursor Toggle              [ ]                     Turns the Screen Cursor off and on without cycling, once set above.
</pre>
Default mouse bindings: **Mouse 4** = cursor lock, **Mouse 3** = back, **Mouse 2** = middle. Change them with `Mouse_Key_Four`, `Mouse_Key_Three` and `Mouse_Key_Two` in the shader file.

## Distortion Corrections *(conditional)*
With `BD_Correction 1`:
<pre>
·Distortion Options·        [On ▼]                  Use this to Turn Off, Turn On, & to use the BD Alignment Guide.
                                                    Default is ON.  [On ▼] [Off ▼] [Guide ▼]
 Barrel Distortion K1 K2 K3 -[◄0►][◄0►][◄0►]+      Adjust Distortions K1, K2, & K3. K stands for coefficient.
                                                    Range -2.0 - 2.0. Default is 0.0.
 Barrel Distortion Zoom    -[◄-0.5▪▪0.0▪▪0.5►]+    Adjust Zoom Distortions. Default is 0.0.
</pre>
When a profile reports the game has barrel distortion instead:
<pre>
·Toggle Barrel Distortion·  [ ]                     Use this if you modded the game to remove Barrel Distortion.
</pre>

## Image Adjustment *(Virtual Reality Mode only)*
<pre>
·Barrel Distortion·         [Off ▼]                 Disable or enable Barrel Distortion A & B, and select between two
                                                    different Blinders.  [Off ▼] [Blinders A ▼] [Blinders B ▼]
 Field of View             -[◄0▪▪▪▪▪▪▪▪▪0.5►]+     Lets you adjust the FoV of the Image. Default is 0.0.
 Polynomial Distortion K1  -[◄0.22►][◄0.22►][◄0.22►]+   Adjust K1_Red, K1_Green & K1_Blue. Range 0.0 - 1.0.
                                                    Default is (R 0.22, G 0.22, B 0.22).
 Polynomial Distortion K2  -[◄0.24►][◄0.24►][◄0.24►]+   Adjust K2_Red, K2_Green & K2_Blue. Range 0.0 - 1.0.
                                                    Default is (R 0.24, G 0.24, B 0.24).
 Theater Modes              [Off ▼]                 Sets the VR shader into theater mode for CellPhone VR or AR Glasses.
                                                    The 2nd option is the same as the first, but zoomed in as a tradeoff.
                                                    [Off ▼] [Theater Mode Normal ▼] [Theater Mode Extended ▼]
                                                    [Theater Mode Max ▼]
</pre>

## Image Effects
<pre>
·Theater Modes·             [Off ▼]                 Sets the shader into theater mode for CellPhone VR or AR Glasses.
                                                    [Off ▼] [Theater Mode Normal ▼] [Theater Mode Extended ▼]
                                                    [Theater Mode Max ▼]
 Field of View             -[◄0▪▪▪▪▪▪▪▪▪0.5►]+     Lets you adjust the FoV of the Image. Default is 0.0.
 Vignette                  -[◄0▪▪▪▪▪▪▪▪▪▪▪1►]+     Soft edge effect around the image.
 SmartSharp                -[◄0.0▪▪▪▪▪▪▪▪▪5.0►]+   Adjust this to clear up the image. This is Smart Sharp Jr, based on the
                                                    main Smart Sharp shader - it takes more push than a basic USM.
 Saturation                -[◄0▪▪▪▪▪▪▪▪▪▪▪1►]+     Lets you saturate the image, basically adds more color.
 Anti-Aliasing              [Off ▼]                 Anti-Aliasing applied to the last output of the 3D image.
                                                    Adaptive approXimate AA is based on LG's modifications to FXAA.
                                                    Needs AXAA.fxh next to the shader. Default is Off.
                                                    [Off ▼] [Adaptive approXimate Anti-Aliasing ▼]
</pre>

## Miscellaneous Options
<pre>
Swap 3D Axis                [ ]                     Swaps the axis the Parallax is generated on. Useful for 3D Pinball
                                                    games - you may have to swap eyes. Default is Off.
</pre>

### Alpha UI
The old PNG-based UI Mask interceptor is gone. UI drawn in depth is now handled through the alpha channel:
<pre>
 Alpha UI                   [ ]                     Check and use the Alpha Channel for UI in Depth. Useful for games that
                                                    store UI elements in the Alpha Channel. Default is Off.
 UI Mode                    [Self-Adjusting UI (Vicinal-Depth) ▼]
                                                    How the alpha channel is interpreted. Fourteen modes:
                                                    [Vicinal-Depth ▼] [Local-Depth ▼] [Avr-Depth ▼] [Guided-Depth ▼]
                                                    [FPS-Alpha ▼] [3rd-Alpha ▼] [Mix-Alpha ▼] [FPTP-Alpha ▼]
                                                    [Min-Alpha ▼] [FPSP-Alpha ▼] [FPMP-Alpha ▼] [FPSP2-Alpha ▼]
                                                    [Min-FPSP-Alpha ▼] [Min-FPSP-Alpha2 ▼]
 UI Bound                  -[◄0▪▪▪▪▪▪▪▪▪▪▪1►]+     Only use if your UI Pops-Out too much.
 UI LetterBox              -[◄-1.0▪▪0.0▪▪▪1.0►]+   Accounts for a Letter Box. Negative values blend, positive values are
                                                    a hard cutoff. Default is 0.0, Off.
 UI Finer Center           -[◄0▪▪▪▪▪▪▪▪▪▪▪1►]+     Gives a finer center mip level.
 UI Read Controller         [ ]                     Reads the Right Trigger of your controller. Needs the Ximp Add-on.
 UI Alpha Isolation         [ ]                     Isolates a narrow band of information in the Alpha Channel.
 UI Narrow                  [ ]                     Only use for when the letterbox is narrow.
 UI FS Disabler             [ ]                     For when a game overlays a full screen effect and the shader needs to
                                                    disable the effect.
 UI LB Disabler             [ ]                     Same, but for when the game does it while using letter box.
 UI LB Flatten              [ ]                     Keeps the letter box as part of the UI but pins it to one flat depth,
                                                    so its edge shows no halo.
</pre>
When a profile turns on the built-in weapon/HUD masking, the whole block above is replaced by one control:
<pre>
 UI Adjust                 -[◄0.0▪▪▪▪▪▪▪▪▪1.0►]+   Gives control over adjusting seeking for UI when it's enabled.
                                                    Step 0.01. Default is 0.0.
</pre>

## 16:10 Options *(only on a 16:10 display)*
<pre>
 Disable AR Scaling Options [ ]                     Disables the 16:10 compatibility options.
 Switch AR Scaling Mode     [ ]                     The alternate scaling mode for 16:10 content.
 Shift Up Scaling Mode      [ ]                     The alternate mode, shifting content down for 16:10 content.
 Side Scaling Mode          [ ]                     For 16:10 games that squeeze the whole 16:9 image in from the sides,
                                                    like AC Black Flag. Applies the exact x0.9 side scaling when the left
                                                    and right bars are detected.
</pre>

***

### ReShade Preprocessor Definitions
***
Set these in **ReShade's Preprocessor Definitions panel** at the bottom of the shader's settings - no file editing needed. Changing one recompiles the shader.

```
Use_2D_Plus_Depth      0   Take a 2D+Depth input instead of generating depth. Forces every other 3D mode off.
Virtual_Reality_Mode   0   VR output. Adds the IPD slider, Blinders, Polynomial Distortion, Theater Modes and
                           Menu Checkerboard.
Super3D_Mode           0   Only under Virtual_Reality_Mode. Close-to-full-res images via channel compression.
Anaglyph_Mode          0   Eleven anaglyph output variants.
Inficolor_3D_Emulator  0   TriOviz Inficolor 3D emulation.
Focus_Depth_Mode       0   Inficolor's Max Depth, Focus, 3D Near Reduction and Auto Focus for the other 3D modes.
DoubleBuffer_Mode      0   Exposes a BUFFER_WIDTH*2 side-by-side texture (DoubleTex) that capture and export
                           add-ons - VRExport, VRScreenCap, KatangaVR - can read through the ReShade add-on API.
                           Silently forced off by 2D+Depth, Anaglyph, Inficolor and Super3D.
HDR_Compatible_Mode    0   HDR support where HDR is available.
Anti_Jitter_Mode       -   Anti-jitter handling. Defaults to whatever the game profile asks for.
Handheld_Mode          -   Lowers depth resolution for handhelds. Defaults to 1 on Intel, 0 elsewhere.
M_Edge                 -   Edge mask behaviour. Defaults to the game profile.
Cancel_Depth_Key       0   Keycode for a "cancel depth" toggle. Numpad decimal is 110. See http://keycode.info/
Set_Custom_Sidebars    1   DX9 only.
```

**Removed since v5.4.0:** `Reconstruction_Mode`, `REST_UI_Mode`, `Frame_Packed_Mode` (Frame Packed 3D is now a checkbox under Stereoscopic Options), `Enable_Deband_Mode` and `Delay_Frame_Mode`.

The Generic Depth Mod settings `GDM_DEPTH_AUTOFIT` and `GDM_WEAPON_DEPTH` are no longer in this list. The add-on turns them on for you. See the [Generic Depth Mod](Generic-Depth-Mod) page.

### In-shader Settings```

### In-shader Settings
***
These still require opening `SuperDepth3D.fx` in a text editor. They live in the block marked `//USER EDITABLE PREPROCESSOR FUNCTIONS START//`.

```
// Barrel Distortion Correction for a non-conforming BackBuffer.
#define BD_Correction 0 //Default 0 is Off. One is On.

// Horizontal & Vertical Depth Buffer resize for a non-conforming DepthBuffer.
// Also enables Image Position Adjust, used to move the Z-Buffer around.
#define DB_Size_Position 0 //Default 0 is Off. One is On.

// Auto Letter Box Correction
#define LB_Correction 0 //[Zero is Off] [One is Auto Hoz] [Two is Auto Vert]

// Auto Letter Box Masking
#define LetterBox_Masking 0 //[Zero is Off] [One is Auto Hoz] [Two is Auto Vert]

// Specialized Depth Triggers
#define SD_Trigger 0 //Default is off. One is Mode A, other modes not added yet.

// HUD Mode is for basic HUD adjustments. Useful for UI elements drawn into the depth buffer -
// Naruto Shippuden: Ultimate Ninja, Titanfall 2, Unreal Gold 227 all do this.
#define HUD_MODE 0 // Set to 1 if basic HUD items are drawn in the depth buffer.

// Mouse button keycodes. 0-4, where 1 is the right mouse button.
#define Mouse_Key_Four 4  //Forward Mouse Button
#define Mouse_Key_Three 3 //Back Mouse Button
#define Mouse_Key_Two 2   //Middle Mouse Button

#define Fade_Key 1 // Set default on mouse 1
#define Fade_Time_Adjust 0.5625 // 0 to 1. Fade time for this mode. Default 0.5625.

// Text Information Key. Default is the Menu key (keycode 93).
#define Text_Info_Key 93

// Shifts the detectors for ZPD Boundary Detection. Normally driven by the game profile;
// set it to 0 or 1 to override.
#define Shift_Detectors_Up SDU

// Fast Trigger Mode - only applies if Overwatch tells the shader to use it. Override with 0 or 1.
#define Fast_Trigger_Mode FTM

// Past this intrusion the ZPD Boundary switches at once. 0 is off. Overwatch sets it.
#define Fast_Trigger_Level FTL

// Turn this on if you want to make your own profiles and submit them to BlueSkyDefender.
// It unlocks extra profiling controls, like the Letter Box Scaler.
#define Profiler_Mode 0
```

**Removed since the old version of this page:** `Legacy_Mode`, `Balance_Mode`, `RE_Fix`, `Invert_Depth`, `Cursor_Lock_Key`, and the `UI_MASK` / `DM_Mask_A.png` / `DM_Mask_B.png` texture interceptor. ZPD balance is now the **Stereo Enhance** slider (under Depth Map), RE handling is folded into the ZPD Boundary, and UI masking is done through the **Alpha UI** options.

***

## Making a Profile from Scratch

### Watch it done first

**[Depth3D Profile Guide Basic](https://www.youtube.com/playlist?list=PLwNAyizu5NBtbpTzs6BoV4SoJNFfEQpI-)** walks through a normal profile from start to finish.
Five parts, in order:

1. [Profile Part One](https://www.youtube.com/watch?v=oF4SBuOEVwo&list=PLwNAyizu5NBtbpTzs6BoV4SoJNFfEQpI-)
2. [Profile Part Two](https://www.youtube.com/watch?v=aIOuhf2xHBQ&list=PLwNAyizu5NBtbpTzs6BoV4SoJNFfEQpI-)
3. [Profile Part Three](https://www.youtube.com/watch?v=FVVB6mKYCHM&list=PLwNAyizu5NBtbpTzs6BoV4SoJNFfEQpI-)
4. [Profile Part Four](https://www.youtube.com/watch?v=4LP9gHsBiZw&list=PLwNAyizu5NBtbpTzs6BoV4SoJNFfEQpI-)
5. [Profile Part Five](https://www.youtube.com/watch?v=Sc6h4dGgcvg&list=PLwNAyizu5NBtbpTzs6BoV4SoJNFfEQpI-)

Watching these will get you further than the notes below, which are only a reminder of the
order to do things in once you have seen it.

### The short version
If the shader says **No Profile**:

1. Turn on **Depth Map View**. You want a black-and-white gradient - dark near you, lighter into the distance.
2. If it looks inverted, switch **Depth Map Selection** from DM0 to DM1.
3. If it looks upside down, tick **Depth Map Flip**.
4. Turn Depth Map View back off. In game, adjust **Near Plane Adjustment** until it looks right. Avoid screen violations - objects sticking out past the frame. It should look like you are looking *into* a portal.
5. Set **ZPD Boundary Detection** to BD1 - BD3 for most games. Move the camera until something near the screen trips it.
6. Set the X of **ZPD Boundary & Transition**: move the camera where things clip the screen, then move X until the pop-out stops where it looks right. 0 is the screen, 0.0 - 0.25 suits most games.

This makes more sense the more profiles you build. Ignore the FPS Focus options for a first profile.

Turn on `Profiler_Mode 1` if you want to make profiles to submit - it unlocks extra profiling controls.

***

## Mouse Pointer
***
<pre>
You can shrink your mouse pointer here:
http://www.rw-designer.com/cursor-set/smalldot

More info: first, enable the CrossCursor in Depth3D (Cursor Selection).

From there, use a program called YoloMouse and add a custom tiny cursor.
You can get it here:
pandateemo.github.io/YoloMouse/

Make a tiny cursor so it's not distracting. You can even make several for different units -
a little X, a little dot, or a little crosshair.
Make it with www.rw-designer.com/online-cursor-editor
image 1
https://cdn.discordapp.com/attachments/458063532567691284/574848158731862020/unknown.png
Once you make it, rename it to one of YoloMouse's built-in cur files. ex: "1.cur"
image 2
https://cdn.discordapp.com/attachments/458063532567691284/574849534945919007/unknown.png
This will NOT solve your problem 100%, but it will mitigate it.
</pre>
I hope this helps.
_________________________________________________________________________________________________________________________________

**More help:** http://www.Depth3D.info &nbsp;|&nbsp; Discord: https://discord.gg/KrEnCAxkwJ
