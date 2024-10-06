# Command line render

SRT can show render progress by using Blender in CLI mode (Command Line, or without GUI if you will). You have two render buttons, Frame or Animation, and next to them, another two (in red). 

![01_buttons](https://github.com/user-attachments/assets/f1101867-60ce-48d7-aa96-cc8f8223ff90)

The bigs ones (Frame and Animation) will prepare the scene, save the project, copy a command line to Clipboard, open Terminal/CMD and close Blender automatically, then paste into Terminal / right mouse into CMD and press Enter to start render. 

The red ones will render directly, but no progress will show up, and Blender's interface will be blocked until render finishes. The only advantage it has this button is that after render finishes, SRT composition project will open automatically (if "Use SRT composition nodes" is enabled).

If you want to change that behavior, you can go to Preferences - Add-ons - Split Render Tool 4 and disable "Set Command line render as default", which will switch buttons order in SRT panel.

![02_add-on_setts](https://github.com/user-attachments/assets/731bb2c2-5aca-46d6-8366-3fb2ae8bfb47)

If you don't want to start Terminal/CMD and close Blender automatically you can disable "Set open Terminal/CMD as default", which will only copy the command to clipboard.  

# Errors

SRT4 has some needs to render properly, so don't panic if you find something like this the first time:

![srt_ERRORS](https://github.com/user-attachments/assets/11543a4f-6cb9-4e98-995c-3f2e9ca49859)

### - Persistent Data

While not necessarily an error, depending on your intentions, may be. If your computer hangs up or reboots while rendering, try to disable it, works 90% of the times (if you already followed "First steps" at the top). 

### - File Format

SRT4 only renders in "OpenEXR" and "OpenEXR Multilayer" formats for best results. If File Format is set to other than "OpenEXR Multilayer", SRT will always use "OpenEXR", no matter what is selected. To get rid of that error just select any of OpenEXR formats.

### - Denoise

SRT4 needs Denoise to be enable while using "Denoise node" split method. Enable it in Render Properties - Sampling.

### - Denoising passes

Same again, SRT4 needs Denoising passes. Enable them in Render Properties - Passes.

# SPLIT RENDER

## First steps

We need to know how much screen can Blender and our GPU render on each project. This is key to get big resolutions without spending too much render time.

So first step is to determine what frame/shot has the most resources consumption, and we can do it easily by looking at render stats bar, the amount of polygons for each frame.
As example, we have a 4GB GPU, now just set a render resolution you think Blender can't render, lets say 1280 × 720, and do a regular render (not with SRT).
- If render is finished, set resolution higher, test again, and keep doing that until you get "Out of GPU" error.
- If you get "Out of GPU" set resolution to a lower value, test again, and keep doing that until Blender finish the render.

Now you know (as an example) that in that project, with that GPU, Blender rendered successfully 850 × 474, and it can't render at 875 × 487.
Remember that 850 × 474 resolution...

## Setting up SRT

#### 1 - Enable SRT:

![03_SplitRender](https://github.com/user-attachments/assets/2dea3a7f-0240-4c07-a957-53ce5666e606)

#### 2 - In "SRT Split Settings" tab:

![04_split_method](https://github.com/user-attachments/assets/18990cdf-59cb-4175-9132-e645fc51b289)

- "Split method" allows you to use Denoise nodes or to Render borders for final image
- Select number of splits you want (Manual splits only works with Denoise node)
- Press "Show tiles size" button, and change number of splits to always have a tile resolution not bigger than your test resolution (in this case, 850 × 474). Remember that less splits are always better (for render times)

![06_split_Show tiles size](https://github.com/user-attachments/assets/65222918-1d1f-4b5b-9403-143b8fb34b86)

#### 3 - In "SRT Options" tab:

- Select if you want to "Use SRT Composition nodes" (directly with rendered tiles), or render final files (OpenEXR Multilayer, one per View Layer, with all enabled passes)

![05_split_options](https://github.com/user-attachments/assets/4ea1063b-d8bc-435c-abe0-292476a663df)

If "Use SRT Composition nodes" is enabled:

- Select if you want to "Mute denoise nodes", that will help to speed up Blender's interface in high resolutions.
- Select if you want "Use nodes" enabled or not, again to speed up Blender's interface in high resolutions.

If "Use SRT Composition nodes" is disabled:

![06_split_options_2](https://github.com/user-attachments/assets/500ceb30-dbf3-4d37-85b5-86ae11578fef)

- Select if you want to "Separate passes" into files instead of using Multilayer format.
- Select if you want to "Separate each View Layer into folders" (If "Separate passes" is disabled).
- Select if you want to "Separate each pass into folders" (If "Separate passes" is enabled).
- Select "Don't delete split images" if you want to save them (Composition file included).

Common options:

- Select if you want to "Use Blender's output". Otherwise it creates a folder called like your Blender project, next to it.
- Select if you want to "Overwrite existing files" (borders and splits only).
- "Persistent Data" is a Blender setting, and it has a huge impact on high resolutions renders success. Disable it if computer hangs up or reboots.

#### 4 - Prepare render:

- Press CLI Render Frame or CLI Render Animation button

![07_render_1](https://github.com/user-attachments/assets/ab11e999-7cd4-4343-a712-d503751e001c)

- Select if you want to open Terminal/CMD. It will copy command line to clipboard, open Terminal or CMD, and close Blender automatically. Otherwise only copies the command to clipboard.
- Select if you want to enable Cycles Debug information.

#### 5 - Start render:

![09_render_3](https://github.com/user-attachments/assets/a19fb792-3f22-4263-a3bd-1b5f2306fd5d)

- Open Terminal/CMD (if Open Terminal/CMD is disabled).
- Paste clipboard to Terminal/CMD and press Enter.

![08_render_2](https://github.com/user-attachments/assets/9bf0fd7a-f999-434d-8714-c7de9292ef49)

# ANIMATED BORDER

This is intend to animate Blender's border region scale and position along the timeline (feature not present in Blender). 

#### 1 - Setup SRT - Animation Border:

- Enable SRT and select "Animated border" in Render method. And select Camera View in your Viewport.

![10_ANIM_BORDER](https://github.com/user-attachments/assets/8cc1bb30-77d4-4b6e-af54-fdf1aa99a801)

- Set Start and End frames in Blender.

![12_Start_End](https://github.com/user-attachments/assets/d80f559b-5a73-43c1-8bad-f57d96190ab2)

#### 2 - Keyframes:

- Scroll to start frame, adjust Border region to your needs and press "Add keyframe" button.

![11_Keyframes](https://github.com/user-attachments/assets/61810c63-5ffd-46ec-8542-8f91cc449f12)

![20_srt](https://github.com/user-attachments/assets/358f7aa8-e34e-4995-972f-9886d3194403)

- Scroll until last frame, adjust Border region again, and add another keyframe.

![22_srt](https://github.com/user-attachments/assets/e3c76d17-3ff5-42d7-9126-8650b86c8070)

#### 3 - Bake Border animation:

- Press "Bake animation" button, and SRT will analyze all frames. Then you will have preview while scrolling the timeline.

![24_srt](https://github.com/user-attachments/assets/c160c92c-5001-4922-89ad-b1c53d3d301c)

- Scroll along the animation to check the bake.

![25_srt](https://github.com/user-attachments/assets/95cf4e99-2ebd-4c1c-8d8e-b98a443d284f)

#### 4 - Refine bake:

- Add more keyframes if you need and bake again each time to see changes.
- When you finish go to SRT Options panel.

![26_srt](https://github.com/user-attachments/assets/35ffda20-0e8e-4d87-a51e-024bcfc8f30f)

#### 5 - Border Options:

- Select if you want to "Create final composition" when render finish. This allows to add your original render to SRT group node instead of creating the nodes manually, and save space (images are cropped to Border region). Otherwise it will only render the images (not cropped, full resolution size)
- Select if you want to "Use Blender's output". Otherwise it creates a folder called like your Blender project, next to it.
- Select if you want to "Overwrite existing files".
- Select if you want to "Use ellipse mask" instead of square mask.
- Select mask fade amount.

#### 6 - Prepare and render the scene:

- Same steps as in [Split Render](https://github.com/OlyDJ/SplitRenderTool4/wiki/How-to-use-this-add%E2%80%90on#4---prepare-render)

# OBJECT BORDER

Animate Blender's border region by analyzing selected objects position on screen. 

#### 1 - Setup SRT - Object Border:

- Enable SRT, select "Object border" in Render method and select Camera View in your Viewport.

![30_srt](https://github.com/user-attachments/assets/d15f7def-221b-4e41-b50f-d17c61fe5493)

- Select if you want to analyze with "Create container" (over selected objects), or directly selected objects (modifiers may slow down a lot the process in some situations).

![31_srt](https://github.com/user-attachments/assets/a030f086-dbdd-478a-8967-eda770463fbb)

#### 2 - Options:

![35_srt](https://github.com/user-attachments/assets/683e9010-e72f-43ad-b904-3836a791eb93)

- Select if you want to "Create final composition" when render finish. This allows to add your original render to SRT group node instead of creating the nodes manually, and save space (images are cropped to Border region). Otherwise it will only render the images (not cropped, full resolution size)
- Select if you want to "Use Blender's output". Otherwise it creates a folder called like your Blender project, next to it.
- Select if you want to "Overwrite existing files".
- Select if you want to "Use ellipse mask" instead of square mask.
- Select mask fade amount.
- Select mask margin amount.

#### 3 - Bake animation:

- Select one or more objects.

![32_srt](https://github.com/user-attachments/assets/22aa217f-af18-43e4-ba69-42ead17a033b)

- Go to first frame of your animation (IMPORTANT).
- Press "Bake objects" button, and SRT will ask you for Container size and location, and analyze all frames. Then you will have preview while scrolling the timeline.

![33_srt](https://github.com/user-attachments/assets/f86f22d8-62a9-4d7f-82b4-00f3a6f5be1d)

#### 4 - Prepare and render the scene:

- Same steps as in [Split Render](https://github.com/OlyDJ/SplitRenderTool4/wiki/How-to-use-this-add%E2%80%90on#4---prepare-render).

# SRT COMPOSITION NODES

![SRT_Compo_1](https://github.com/user-attachments/assets/431e9bbe-1c14-429d-afcc-30264d91b951)

If Composition nodes option is used on any render method, after render SRT will create a new project. 

![SRT_Compo_2](https://github.com/user-attachments/assets/af32f618-22be-41a5-8582-91eb463fcd6c)

All tiles are merged into a group (one per View Layer) that contains all its passes, ready to start compositing.

![SRT_Compo_3](https://github.com/user-attachments/assets/b74ea8ba-f6c2-453b-9054-845c610c7660)

![SRT_Compo_6](https://github.com/user-attachments/assets/82bfac51-29d7-4a88-ad92-7b246afb0c56)

From there you just need to add Alpha Nodes and combine your layers.

![SRT_Compo_7](https://github.com/user-attachments/assets/76783880-0b72-4f21-81a1-32abb4ab8ff1)

You have a button to mute/unmute all Denoise nodes at once, which is very useful at high resolutions.

![SRT_Compo_9](https://github.com/user-attachments/assets/78e3f1f3-2229-45af-9fd9-75579dab9ac0)

![SRT_Compo_8](https://github.com/user-attachments/assets/9abe5961-40a5-4848-ab7a-e9d9a3c8e1c7)
