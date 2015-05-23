ShootOFF started with the premise that laser dry fire training can be enhanced by using a commodity webcam attached to a computer to detect shots. It has since grown to support precise shot detection on targets and non-trivial training protocols. 

### Installation

There are two ways to use ShootOFF:

1. Run from the link on the right menu bar of the  ShootOFF [homepage](http://phrack.github.io/ShootOFF/). This option will help you install dependencies if you do not already have them and comes with automatic updates, thus you will always be using the newest stable version of ShootOFF.
1. Download the zip file version and run it locally by double clicking ShootOFF.jar. To use this option you must have Java 8 installed with JavaFX. The easiest way to get all of the dependencies is to simply install [Oracle's](https://java.com/en/download/) version of the JRE. This option requires you to manually update every time a new version of ShootOFF is shipped.

We recommend you use the first option, but if you have problems with it, use the second.

### Your First Training Session

1. Enter the folder called "targets" in your ShootOFF directory. Select SimpleBullseye_score.png, open it, and print it using your printer.
1. Tape your printed target to your wall. Ensure the target is flat by using a piece of tape on each corner.
1. Point your webcam squarely at the target you taped to the wall. If the camera is not square with the paper target, shapes on the target may be distorted which can decrease the precision of shot detection on targets. You should also ensure that there are no bright sources of light in the path of the camera.
1. Ensure your webcam is connected to your computer and functioning, then run ShootOFF. When ShootOFF starts, you will see a feed from your webcam on ShootOFF's main window. Now is a good time to make additional adjustments to your webcam if necessary. For example, if shots are being detected even though you are not shooting, you may want to decrease the brightness on your camera or darken the room.
1. On ShootOFF's menu bar, select "Targets" then "Add" and click "SimpleBullseye_score". This will add a virtual target to your webcam feed that matches the target you have taped to the wall. Click the virtual target and either use your mouse by clicking and dragging or the arrow keys on your keyboard to move the virtual target over the paper target on your webcam feed. You can resize the virtual target by moving your mouse to the edge of the target until the resize cursor appears and click and drag or hold shift while hitting the arrow keys. See [[Adding a Virtual Target | Adding-A-Virtual-Target]] for additional information.
1. Turn on a training protocol appropriate for this target by selecting "Training" on the menu bar then "Shoot for Score". Now, shots that land on a region of the paper target that have a score will be precisely detected and the point value assigned the region will be added to your overall score. Your score will be displayed on the top left the webcam feed. You can clear all shot markers and reset the current training protocol by clicking the "Reset" button. This will reset your score to 0 when using Shoot for Score.

You are not obligated to use a paper target or even to turn on a training protocol. As soon as ShootOFF starts running, it will immediately start detecting shots and mark any shot that it detects on the webcam feed.