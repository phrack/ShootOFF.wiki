The webcam feed is provided using's Sarxos's [webcam-capture](http://webcam-capture.sarxos.pl/) library and analyzed using a custom algorithm. The default shot detection algorithm proceeds in three phases.

## Phase 1

1. The most recent frame is read from the webcam.
1. The frame is passed through a filter to identify its color temperature and brightness on a pixel-by-pixel basis. Brightness and color averages per pixel are maintained across the last five frames.
2. The frame is passed through filters to heat or cool all colors to an ideal temperature and to dim pixels that are brighter than ideal and not indicative of a shot. A shot is indicated by a pixel getting much more red or green than average. Bright pixels fall above thresholds that are adapted based on how bright the overall frame is. Brighter frames need lower thresholds because there will less of a difference between a shot and light in the frame.
1. The filtered frame is converted to gray scale, where each pixel is represented as a single byte. The byte value represents the intensity of the pixel, where lower numbers are closer to black, higher numbers are closer to white, and numbers in the middle are some shade of gray. High intensity pixels are those pixels which are bright, like pixels sensed around reflected light such as that from a lit light bulb or laser dot.

## Phase 2:

1. The frame is split into 9 different regions where a non-adaptive binary threshold is used to search each independently for very bright pixels. Splitting the frame ensures shot detection will still work in other regions even if one is particularly noisy. This intensity threshold is one dimension that can be adjusted to improve detection accuracy based on lighting conditions and the laser used. A brighter laser can use a higher threshold, which will filter out more noise from light sources in the room.
1. The color of the shot is detected by taking the first six pixels from the shot down and to the right diagnoally, converting them to HSB, then calculating their tones to count the number of red and green pixels. The largest number that is greater than two wins. If no count is greater than two, the shot is assumed to be noise.
1. The center of the shot is approximated by searching diagonally from the pixel the shot was found at until pixels are no longer white. The pixel the shot was found at is the top left coordinate of the shot due to how step 2 proceeds and the center is off white to a webcam. This gives an imperfect but close bounding box for the shot that can be used to approximate the center.

### Phase 3: 

1. The shot is passed to shot processors that decide whether or not the shot should be acknowledged. Malfunction and virtual magazine processors may be configured but are not on by default. However, a deduplication processor is always. It is used to remove shots that happen close to each other in space and faster than Jerry Miculek can pull a trigger. This removes all duplicated shots except those where the trigger pull is very sloppy (thus moving the "second" shot too far from the first). 