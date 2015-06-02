### What version of Java does ShootOFF require?

You must use Java 8u40 or newer. Older versions do not include code ShootOFF requires.

### Will ShootOFF work with my laser trainer?

ShootOFF is not intended to lock you into any specific hardware because [vendor lock-in](http://en.wikipedia.org/wiki/Vendor_lock-in) is gross. As a result, you should be able to use ShootOFF with any laser trainer where pulling the trigger makes a laser turn on, although you may need to do a bit of additional [[configuration | Configuration]] to make shot detection work well with your trainer.

### How do I change the webcam feed resolution?

We do not allow configuration of the resolution of webcam feeds because increasing the size of a feed has performance implications. If you increase the resolution beyond the default ShootOFF prefers, the search space for a shot is larger because there are more pixels. This means that [[shot detection | How-Shot-Detection-Works]] slows down because it has to look at more pixels to figure out where the shot was. The default resolution was chosen because it is extremely widely supported by webcams and it is a decent balance between performance and display size. There are two possible ways forward if we want to allow this someday:

1. We could make it configurable and leave it to the user to figure it out. This has the downside that some users may not realize why ShootOFF is performing slower at higher resolutions. It may make sense to only allow the resolution to be configured by the terminal as people who use the terminal are likely to be more technical.

1. Use a smaller resolution for shot detection, but display a larger resolution. This eliminates the performance issue, and translating from the smaller frame to the larger one to place shot indicators is easy (it's already done for the projector arena). This could be combined with 1. 

### Will ShootOFF be ported to mobile?

It's possible this might be easy to do via [JavaFXPorts](http://javafxports.org), but here are considerations for porting manually:

The ShootOFF backend is already mostly compatible with Android. However, Android's version of Java is stale (it's missing features found in Java 8) and it does not currently support JavaFX. As a result, manually porting to Android would require someone to port the code to an older version of Java and create a mobile GUI. While none of this is technically difficult and ShootOFF is not far from the mark, we currently do not have a volunteer that is willing to do it. 

### I have an idea, can you implement it?

People have mentioned a lot of really cool ideas to us that have not made any version's roadmap because we are currently more interested in maturing the basic features of ShootOFF and in growing the user and contributor base. If you'd like to take a shot at implementing your idea, pull requests are always welcome and we're happy to help as long as you are seriously contributing. Here are examples of cool ideas we've received:

* Create a training protocol that simulates an Appleseed session.
* Use the edge detection algorithms available in OpenCV to automatically line up targets on the webcam feed and draw initial target regions in the target editor.
* Present additional diagnostic information to help a shooter with their trigger pull.
* Use speech-to-text to allow the user to call out common ShootOFF commands (e.g. reset).
* Create a calibration mode that automatically configures ShootOFF to detect shots correctly while removing noise.

### Your YouTube video(s) suck, why don't you make better ones?

The current contributors are more interested in writing code than making videos. If you can do better, we'd be happy to replace the videos on the channel with your submissions. We are happy to provide the video, scripts, and audio from existing videos as well. 