The Projector Arena is used for animated targets and can be accessed under the Projector menu on the main ShootOFF window.

If you would like to buy a projector, we recommend selecting one where the brightness can be configured and whose native resolution is at least 800x600 to ensure the arena has enough space. Smaller resolutions will work too, they just aren't as convenient. At the time of this writing, projectors with resolutions of 800x600 start at about $200. This is quite an investment for dry fire practice: ensure you have another use for the projector (e.g. gaming, watching movies, etc.). 

To use a projector: connect the projector to your computer and turn it on, point your webcam at the projection, ensure the webcam tab that is showing the projection feed is selected, and click Projector -> Start Arena to open the Projector Arena. When the arena is opened it will try to automatically find the projector, full screen on the projector, and auto-calibrate. If everything goes well, you are ready to add targets and start shooting as soon as you open the arena. The checkered grid shown here is how ShootOFF finds the arena and its bounds automatically, it will disappear as soon as auto-calibration completes:

![Auto-calibrate](https://github.com/phrack/ShootOFF/blob/gh-pages/wiki_images/auto-calibrate.png?raw=true)

If the arena opens on the wrong display you can hit ESC or F11 (CONTROL + COMMAND + F on Mac) to exit fullscreen. Move the arena to your projector and hit F11 (CONTROL + COMMAND + F on Mac) to put the arena back in fullscreen mode. This will teach ShootOFF which screen is your projector to ensure the arena is opened in the correct place in the future.

If auto-calibration fails, scroll to the bottom of this page to learn how to manually calibrate.

At any point you can set calibration options to one of the three options under Projector -> Calibration Options:

* Detect everywhere: continue detecting shots on the entire feed. 
* Only detect in projector bounds: do not attempt to detect shots that fall outside of the projection bounds (as detected by autocalibration or set manually -- see below)
* Crop feed to projector bounds: this crops frames to the bounds of the projection as soon as it comes of the camera, thus it is a superset of only detecting in the projector bounds.

We recommend you use one of the latter two options because they allow shot detection filters to tune themselves to the projection area. These settings improve performance by stopping ShootOFF from searching for shots in regions that aren't of interest. You should only use "Detect everywhere" if you need to detect shots outside of the projection.

Add targets to the Projector Arena under Projector -> Add Targets and use training exercises as normal. Training exercises that require the projector arena are disabled unless the arena is open. Shoot at the arena on the projection.

You can add a background image by clicking Projector -> Background and selecting either one of the default backgrounds or an image from your own computer. 

# Manually Calibrating

If auto calibration fails, you must manually calibrate the arena. The basic manual calibration process is:

1. Ensure your webcam is placed such that the webcam feed on the main ShootOFF window is showing essentially only the projection.
2. Ensure the camera and the projection are square with each other.
3. Align the purple region over the projection by moving and resizing it the same way you would a target and hit Projector -> Stop Calibrating.

You can hit Projector -> Calibrate if you need to calibrate again in the same session.

![Projector Calibration](https://github.com/phrack/ShootOFF/blob/gh-pages/wiki_images/calibration.png?raw=true)