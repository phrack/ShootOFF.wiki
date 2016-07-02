ShootOFF supports displaying targets at precise real-world sizes.  This feature is called perspective projection.  Distance perspective can scale a target to the appropriate size to mimic both its physical counterpart and physical distance.  This feature is not available in the release version of ShootOFF currently.

# Requirements for perspective projection

There are requirements for perspective projection. Any two out of three of the following points are mandatory--if just one is missing it will be automatically calculated.

1. A camera that is supported by ShootOFF

    The camera focal length, sensor width, and sensor height at the current camera input resolution is needed.  ShootOFF maintains a list of supported cameras.  This information may be available online for other cameras, or can be derived through highly accurate calculation of the two other parameters.

1. The distance between the camera and the projection screen

   This distance, if given by the user, must be accurate to within a several millimeters (1/4") for precise perspective projection.  A soft tape measure is recommended.

1. A paper pattern placed on the wall

    A checkerboard pattern printed on a standard US Letter 8.5" x 11" piece of paper and placed inside the sight of the camera but outside the projection area.  This paper gives ShootOFF a reference to a known size.  We do not have an option for any other paper size, such as A4.  If we receive enough requests for supporting A4, we will consider it.

The paper should be printed on non-glossy (matte) paper with non-glossy ink or toner.  There must be enough light for the pattern to be clearly visible in the camera feed.  This pattern only needs to be seen during ShootOFF auto-calibration.

# Using Perspective Projection

