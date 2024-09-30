QUESTION:

I've tried the difference between render normally (F12) and with SRT splitting the image into 384 splits... Normal render took 30s to finish, while SRT needs almost 2 minutes. Is this normal? Because it is too much difference.

ANSWER:

First of all, SRT (Split Render) is intended to work with very high resolutions (8K, 16K, 32K, etc), or with very big projects that a 2GB (for example) graphics card can't process. 
SRT processes are time consuming. The more splits, the more time will be needed to process them. So try to render with less splits. I've managed to render a 16K image with just 6 splits.
OpenEXR Multilayer format has some impact in time consuming, but the benefits of having all passes in the same file wins...

----------------

QUESTION:

How can you managed to render a 16k image with just 6 splits? I've tried even 24 splits and render process crashes or Blender crashes. Any advice?

ANSWER:

First of all, complex scenes will fill out GPU memory faster than normal scenes. This means that there isn't a preset for everyone, you need to adjust some settings according to your scene.

As a reference:

- Crash at first stages (during border renders): it means that your GPU memory is not enough to handle the border size. Usually by disabling "Persistent Data" in Performance Tab (Render panel) will be enough to render the scene. Also disabling "Use Spatial Splits" and "Use Curves BVH" will have impact in render success.
- Crash at render stages (split renders): it means that your GPU memory is not enough to handle the cropped region size. Set Splits to a higher value (you can see the crop size in SRT Info panel).

----------------

QUESTION:

Why is "Render animated border" button greyed? I can not render anything...

ANSWER:

In order to be able to render, SRT needs at least 2 keyframes to process it. 
You just need to create keyframes with the "Add keyframe" button along the timeline, while changing crop region size or position. Same as any other property, but with "Add keyframe" button.

----------------

QUESTION:

Are you kidding me? Why is "Render animated border" button greyed even after keyframes creation? This add-on does not work (to not say that is a sh**...)

ANSWER:

Hehehe... SRT needs to process all frames information before any render. It is a fast process, which ensures every frame and mask to be where is meant to...
When you finish to create keyframes, press "Bake animation" button. The player starts the animation, and when finished, the "Render animated border" button will be enabled.

----------------

QUESTION:

While previewing the final composition (Animated border), why some frames are hided and/or the blurred mask (either square or ellipse) doesn't look right?

ANSWER:

When Render is started, SRT takes the current Start and End frames to process. The Image Node then is set based on those frames, but it ignores if there are more frames rendered before. The issue is that baked frames information is used entirely to create keyframes to every frame in bake.
To solve it, in the Image Node, set "Frames", "Start Frame" and "Offset" values according to your rendered files (just take a look at your render folder). 

----------------

QUESTION:

I've set up Blur Edges to 30 pixels, but the final image has no blur on the edges at all. What happened?

ANSWER:

SRT automatically detects the size of crop region, and compares it with the size set on Blur Edges option. If the blur size is bigger than the crop size, then SRT ignores the setting. That is perfectly normal, and is not an add-on limitation or bug.
You are trying to add a blur size bigger than the image, so the square borders would be visible. To solve it you need to lower Blur Edges value, or set crop region bigger. 

----------------

QUESTION:

While rendering each part, takes (for example) around 30 seconds. Only sometimes, from one of those parts, the rendering time increases drastically. Why?

ANSWER:

Usually the reason is because render region size is almost to the limits of your GPU's capabilities. Less splits means less render times, but in that case maybe is better to select more splits.

----------------