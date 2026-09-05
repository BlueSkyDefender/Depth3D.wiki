## Depth Map

<img src="https://raw.githubusercontent.com/BlueSkyDefender/Depth3D/master/.github/DepthOptions.png" width="720" height="200">

***
### Depth Map Selection 
<pre>
 [DM0 Normal ▼]          This sets zBuffer linearization. [DM0 Normal ▼] [DM1 Reversed ▼]
</pre>
<img src="https://raw.githubusercontent.com/BlueSkyDefender/Depth3D/master/.github/Depth3DReverseDepth.gif" width="900" height="200">

### Depth Map Adjustment 
<pre>
-[◄▪7.5▪▪▪▪▪▪▪►]+        This allows for you to adjust the zBuffer precision on the fly.
</pre>
<img src="https://raw.githubusercontent.com/BlueSkyDefender/Depth3D/master/.github/Depth3DAdjustDepth.gif" width="900" height="200">

### Depth Map Offset
<pre>
-[◄▪▪▪▪0.0▪▪▪▪►]+        Depth Map Offset is for non-conforming ZBuffer. Almost all the time leave this setting alone.
</pre>
<img src="https://raw.githubusercontent.com/BlueSkyDefender/Depth3D/master/.github/Depth3DOffset.gif" width="900" height="200">

### Auto Depth Adjust
<pre>
-[◄▪0.100▪▪▪▪▪►]+        Automatically scales depth so it fights out of game menu pop out.
</pre>
<img src="https://raw.githubusercontent.com/BlueSkyDefender/Depth3D/master/.github/Depth3DAutoAdjust.gif" width="900" height="200">

### Depth Map Flip
<pre>
 [ ]                     Flip the depth map if it is upside down.
</pre>
<img src="https://raw.githubusercontent.com/BlueSkyDefender/Depth3D/master/.github/Depth3DDepthFlip.gif" width="900" height="200">

### Self Explained options
<pre>
Depth Detection             [Off ▼]                 Use this to disable/enable in game Depth Buffer Detection.[Off ▼] [Detection +Sky ▼] [Detection -Sky ▼] [ReShade's Detection ▼]
Depth Map View              [Off ▼]                 Use this for debugging depth related issues.
</pre>

***
## API Tab
<img src="https://raw.githubusercontent.com/BlueSkyDefender/Depth3D/master/.github/ReShadeAPITab.gif" width="900" height="200">

***
### Aspect Ratio
<pre>
[ ] Use aspect ratio heuristics                        Automatically tries to use the best buffers based on Aspect Ratio of your main resolution.
</pre>
### Copy Depth
<pre>
[ ] Copy Depth buffer before clearing operations       This makes a copy of the depth buffer before the game can clear it so it can be used in ReShade.
</pre>
### User Depth Selection
<pre>
[x] > 0x00000*********** | Resolution | Draw Calls ==> Vertices |               So this lets users select their own Depth Buffer based on the information provided. 
[ ] > 0x00000*********** | Resolution | Draw Calls ==> Vertices | Warning       So this does not let the user select their own Depth Buffer based on the information provided.  The warning may show as MSAA if this is the case disable it in the majority of games.
</pre>
