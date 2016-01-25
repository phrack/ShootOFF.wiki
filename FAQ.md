### What webcam should I buy?

We recommend you use either the Logitech c270 (http://www.amazon.com/Logitech-Webcam-Widescreen-Calling-Recording/dp/B004FHO5Y6/) or the Microsoft LifeCam HD-3000 (http://www.amazon.com/Microsoft-LifeCam-HD-3000-Webcam-T3H-00011/dp/B008ZVRAQS/). You can use other webcams, but some cameras compress the video from the camera before video frames are sent to your computer. This compression can remove details like your shots before software gets a chance to look for them. This is the most common problem people have using ShootOFF.

We are currently researching higher-end cameras to recommend, but this takes time because we are trying to find a camera that is high FPS, with high quality video, and that we can reliably control from software in Windows, Linux, and Mac OS X. 

### What projector should I buy?

What else do you plan to do with your projector? If you're just planning to use ShootOFF, people have successfully used 15 year old surplused projectors that are huge and act nicely as a space heater while shooting. Others have been happy with very cheap, low resolution projectors that are sometimes available for $30 (www.amazon.com/dp/B00MVPVZ6A/ref=sr_ph_1?ie=UTF8&qid=1437408242). However, these can be a bit dim and hard to see: http://i.imgur.com/Q4KnCyb.jpg. For a projector with a great range of colors that is bright and configurable enough to easily use for movies, gaming, and ShootOFF, we recommend the Optoma gt760 or a newer version of the same model.

Having said that, there are a couple of parameters worth watching in particular if you want to shop around:

- Get the best lumens range you can get for your money. This can make the difference between being unable to see the projection unless the room is totally dark vs. comfortably using the projector in many different circumstances.

- Try not to go with a native resolution lower than 800x600. The native resolution is the most important resolution point because it dictates how much room you actually have to work with. Anything less than 800x600 starts to get cramped very quickly when adding targets.

- Check to see if anyone claims to have successfully watched a movie with the projector. Some low end projectors can't handle motion well, which leads to stuttering or things seemingly jumping out of nowhere wherever motion occurs.

Additional suggestions:

- Try ShootOFF without a projector first. You can use paper targets and a webcam just fine. If you have problems with ShootOFF in general you'd rather know now than after you spend money on a projector (the most common problem is people trying to run ShootOFF on 8+ year old laptops that just aren't powerful enough).

- Many bigger city libraries will check out projectors for a day. Check out your local library. If this is an option it would give you a chance to try everything out and see what you really care about feature wise before buying.

- Don't skip the [[tips page|Camera-Setup-Tips]]

### What if I don't want to buy a projector but want to use the projector arena anyway?

**NOTE: We do not support the "hacks" discussed in this section. If you try one of these approaches and it doesn't work for you, we will not spend time helping you troubleshoot your setup.**

You can use the projector arena on a TV or monitor by placing a sheer curtain (e.g. http://www.ikea.com/us/en/catalog/products/90232331/) or tracing paper over the display. For bright screens, you can get away with using thin printer paper. These "hacks" are required because most modern displays have anti-glare measures that absorb too much of a trainer's light.

### What version of Java does ShootOFF require?

You must use Java 8u40 or newer. Older versions do not include code ShootOFF requires.

### The chimes for diagnostic messages get annoying, can I turn them off?

If the message has this icon next to it the chime is on for that specific message:

![Sound On Icon](https://raw.githubusercontent.com/phrack/ShootOFF/master/src/main/resources/images/sound.png)

Clicking the message will flip the icon and mute the chime for the clicked message:

![Mute Icon](https://raw.githubusercontent.com/phrack/ShootOFF/master/src/main/resources/images/mute.png)

The fact that you muted the chime for a specific message is saved across ShootOFF sessions.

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

* Use the edge detection algorithms available in OpenCV to automatically line up targets on the webcam feed and draw initial target regions in the target editor.
* Present additional diagnostic information to help a shooter with their trigger pull.
* Use speech-to-text to allow the user to call out common ShootOFF commands (e.g. reset).