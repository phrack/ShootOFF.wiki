You can record your shooting sessions by hitting Training -> Record Session. The session recorder maintains performance and reduces the size of saved sessions by recording events and playing them back in a session viewer instead of recording video. Events are linked to the camera they happen on. The following events are currently recorded:

- Shot (including what target and region was hit, if any)
- Target added
- Target removed
- Target resized
- Target moved
- Training protocol message

You can stop recording by hitting Training -> Stop Recording or by closing ShootOFF. Your session will be saved as soon as you stop recording.

![Session viewer with two sessions and the default camera selected for the viewed session.](https://github.com/phrack/ShootOFF/blob/gh-pages/wiki_images/session_viewer.png?raw=true) 

Click Training -> View Sessions... to view your saved sessions. All of your saved sessions are shown on the left. Clicking one of the sessions populates the middle of the viewer with a tab for each camera you had during the session and populates the right side of the viewer with the events for the currently selected camera. You can navigate through events in any of the following ways:

- Click the forward and backward arrows at the bottom left of the middle, next to the slider.
- Move the slider at the bottom middle back and forth.
- Click a listed event on the right hand side of the viewer.

When a new event is processed the middle of the viewer shows the state of the camera feed at the time the event was recorded. Any missing data (e.g. the actual image from the camera) is the result of events that are currently not supported.