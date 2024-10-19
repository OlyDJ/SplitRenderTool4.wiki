SRT4 CHANGELOG

v4.0:

- Initial release

v4.0.1

- Fixed Persistent Data panel incorrect location.
- "Object Border": Added Bake button verification and Warning info. Now if object/s does not contain mesh output (ex: only instances), the button is greyed out, and a warning appears. You can add "Realize instances" nodes if you want.
- "Object Border": Fixed crop node, which was causing no blur on edges.
- "Object Border": Fixed Container not being removed, if after pressing Bake button, operator is cancelled. Now when Reset Bake is pressed, container will be removed too.
- "Object Border": Fixed container parent, not updating it when Reset Bake is pressed. Now parent is deleted on each Reset Bake.
- "Object Border": Columns layout for adjusting container location, rotation and scale. Now is easy to select all 3 sliders at the same time.
- "Object Border": Properly disabled Bake Animation button if no object is selected.
- "Object Border" and "Animated Border": Fixed View Layers error while creating composition project, if any View Layer changed Enable status between Bake and Render processes. 
- Added "Connect SRT node" option to SRT Compositing Editor panel. Select your original Image node render and SRT node and all passes will connect automatically. 
- Added more info to some popups.
- Fixed SRT Compositing Editor panel showing in Shader Editor and Geometry Nodes Editor too (now only in Composition Editor).
- Fixed SRT Compositing Editor "Mute/Unmute" button not showing up if "Use Nodes" had not been enabled in that particular project.