The webcam feed is provided using's Sarxos's [webcam-capture](http://webcam-capture.sarxos.pl/) library and analyzed using a custom algorithm. The default shot detection algorithm proceeds in three phases.

## Phase 1

1. The most recent frame is read from the webcam.
1. The frame from the webcam is converted to gray scale, where each pixel is represented as a single byte. The byte value represents the intensity of the pixel, where lower numbers are closer to black, higher numbers are closer to white, and numbers in the middle are some shade of gray. High intensity pixels are those pixels which are bright, like pixels sensed around reflected light such as that from a lit light bulb or laser dot.
1. A non-adaptive binary thresholding operation is performed on the gray scale image, which converts every pixel below an intensity threshold to black and those above the threshold to white. The intensity threshold is one dimension that can be adjusted to improve detection accuracy based on lighting conditions and the laser used. A brighter laser can use a higher threshold, which will filter out more noise from light sources in the room.
1. A counting bloom filter is used to eliminate noise from the image.  An adjustable number of previous frames are stored.  Those frames are bitwise AND together, then NOT'd, to create a mask.  This mask is applied over the current frame before the shot detection algorithm is run on the frame.  The oldest frame in the bloom filter is then ejected and replaced with the new one.

## Phase 2:

1. The results of thresholding are split into regions, where the remaining steps are performed on each region separately. This ensures shot detection will still work in other regions even if one is particularly noisy.
1. A matrix operation is performed to find maximums and minimums in the current region. This operation returns the location of the brighest pixel in the region. Assuming lighting conditions are acceptable and the intesity threshold is a reasonable value, this will be a laser dot.
1. The color of the shot is detected by determining which RGB component in the original webcam frame at the shot location is the biggest. The biggest component must be at least 5% bigger than the other components, otherwise the detected shot is assumed to be noise. 
1. The center of the shot is approximated by searching diagonally from the pixel the shot was found at until pixels are no longer white. The pixel the shot was found at is the top left coordinate of the shot due to how step 2 proceeds and the center is off white to a webcam. This gives an imperfect but close bounding box for the shot that can be used to approximate the center.

### Phase 3: 

1. The shot is passed to shot processors that decide whether or not the shot should be acknowledged. Malfunction and virtual magazine processors may be configured but are not on by default. However, a deduplication processor is always. It is used to remove shots that happen close to each other in space and faster than Jerry Miculek can pull a trigger. This removes all duplicated shots except those where the trigger pull is very sloppy (thus moving the "second" shot too far from the first). 