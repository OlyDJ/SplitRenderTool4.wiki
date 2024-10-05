# SRT TUTORIAL

## SPLIT RENDER

### First steps

We need to know how much screen can Blender and our GPU render on each project. This is key to get big resolutions without spending too much render time.

So first step is to determine what frame/shot has the most resources consumption, and we can do it easily by looking at render stats bar, the amount of polygons for each frame.
As example, we have a 4GB GPU, now just set a render resolution you think Blender can't render, lets say 1280 × 720, and do a regular render (not with SRT).
- If render is finished, set resolution higher, test again, and keep doing that until you get "Out of GPU" error.
- If you get "Out of GPU" set resolution to a lower value, test again, and keep doing that until Blender finish the render.

Now you know (as an example) that in that project, with that GPU, Blender rendered successfully 850 × 474, and it can't render at 875 × 487.
Remember that 850 × 474 resolution...

### Command line render

SRT can show render progress by using Blender in CLI mode (Command Line, or without GUI if you will). You have two render buttons, Frame or Animation, and next to them, another two (in red). 

![01_buttons](https://github.com/user-attachments/assets/f1101867-60ce-48d7-aa96-cc8f8223ff90)

The bigs ones (Frame and Animation) will prepare the scene, save the project, copy a command line to Clipboard, open Terminal/CMD and close Blender automatically, then paste into Terminal / right mouse into CMD and press Enter to start render. 

The red ones will render directly, but no progress will show up, and Blender's interface will be blocked until render finishes. The only advantage it has this button is that after render finishes, SRT composition project will open automatically (if "Use SRT composition nodes" is enabled).

If you want to change that behavior, you can go to Preferences - Add-ons - Split Render Tool 4 and disable "Set Command line render as default", which will switch buttons order in SRT panel.

![02_add-on_setts](https://github.com/user-attachments/assets/731bb2c2-5aca-46d6-8366-3fb2ae8bfb47)

If you don't want to start Terminal/CMD and close Blender automatically you can disable "Set open Terminal/CMD as default", which will only copy the command to clipboard.  

### Setting up SRT

#### 1 - Enable SRT and select "Split render" in Render method.

![03_SplitRender](https://github.com/user-attachments/assets/2dea3a7f-0240-4c07-a957-53ce5666e606)

#### 2 - In "SRT Split Settings" tab:

![04_split_method](https://github.com/user-attachments/assets/18990cdf-59cb-4175-9132-e645fc51b289)

- "Split method" allows you to use Denoise nodes or to Render borders for final image
- Select number of splits you want (Manual splits only works with Denoise node)
- Press "Show tiles size" button, and change number of splits to always have a tile resolution not bigger than your test resolution (in this case, 850 × 474). Remember that less splits are always better (for render times)

![06_split_Show tiles size](https://github.com/user-attachments/assets/65222918-1d1f-4b5b-9403-143b8fb34b86)

#### 3 - In "SRT Options" tab:

![05_split_options](https://github.com/user-attachments/assets/4ea1063b-d8bc-435c-abe0-292476a663df)

- Select if you want to "Use SRT Composition nodes" (directly with rendered tiles), or render final files (OpenEXR Multilayer, one per View Layer, with all enabled passes)

If "Use SRT Composition nodes" is enabled:

- Select if you want to "Mute denoise nodes", that will help to speed up Blender's interface in high resolutions.
- Select if you want "Use nodes" enabled or not, again to speed up Blender's interface in high resolutions.

If "Use SRT Composition nodes" is disabled:

![06_split_options_2](https://github.com/user-attachments/assets/500ceb30-dbf3-4d37-85b5-86ae11578fef)

- Select if you want to "Separate passes" into files instead of using Multilayer format.
- Select if you want to "Separate each View Layer into folders" (If "Separate passes" is disabled).
- Select if you want to "Separate each pass into folders" (If "Separate passes" is enabled).
- Select "Don't delete split images" if you want to save them (Composition file included).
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

## ANIMATED BORDER

This is intend to animate Blender's border region scale and position along the timeline (feature not present in Blender). 

0 - Enable SRT.

1 - Select "Animated border" in Render method. And select Camera View in your Viewport.

2 - Go to first frame you want to render.

3 - Adjust Border region to your needs.

4 - Press "Create keyframe" button in SRT panel.

5 - Scroll until last frame you want to render.

6 - Adjust Border region to your needs.

7 - Press "Create keyframe" button in SRT panel.

8 - Press "Bake animation" button, and SRT will analyze all frames. Then you will have preview while scrolling the timeline.

9 - Add as many keyframes as you need, and re bake each time to see changes.

10 - When you finish go to SRT Options panel.

11 - Select if you want to "Create final composition" when render finish. This allows to add your original render to SRT group node instead of creating the nodes manually, and save space (images are cropped to Border region). Otherwise it will only render the images (not cropped, full resolution size)

12 - Select if you want to "Use Blender's output". Otherwise it creates a folder called like your Blender project, next to it.

13 - Select if you want to "Use ellipse mask" instead of square mask.

14 - Select mask fade amount.

## OBJECT BORDER

Animate Blender's border region by analyzing selected objects position on screen. 

0 - Enable SRT.

1 - Select "Object border" in Render method. And select Camera View in your Viewport.

2 - Select if you want to analyze with "Create container" (over selected objects), or directly selected objects (modifiers may slow down a lot the process in some situations).

3 - Select if you want to "Create final composition" when render finish. This allows to add your original render to SRT group node instead of creating the nodes manually, and save space (images are cropped to Border region). Otherwise it will only render the images (not cropped, full resolution size)

4 - Select if you want to "Use Blender's output". Otherwise it creates a folder called like your Blender project, next to it.

5 - Select if you want to "Use ellipse mask" instead of square mask.

6 - Select mask fade amount.

7 - Select mask margin amount.

8 - Select one or more objects.

9 - Go to first frame of your animation (IMPORTANT).

10 - Press "Bake objects" button, and SRT will analyze all frames. Then you will have preview while scrolling the timeline.

