Training exercises are what make ShootOFF fun. While we always enjoy seeing new exercises you create, as of 3.8 we no longer accept new default training exercises from developers that are not ShootOFF core developers. This is the case both because additional training exercises increase our support burden when included as defaults and because ShootOFF already includes a large number of default exercises (i.e. we don't want to increase the number of options even further for new users unless they intentionally seek out additional plugins). 

Training exercises are written in [Java](https://en.wikipedia.org/wiki/Java_%28programming_language%29) and can be quite powerful. At the end of the day, an exercise can do anything you are competent to program. ShootOFF provides an API for training exercises. These APIs are implemented in the following classes:

[com.shootoff.plugins.TrainingExerciseBase](https://github.com/phrack/ShootOFF/blob/master/src/main/java/com/shootoff/plugins/TrainingExerciseBase.java) <br />
[com.shootoff.plugins.ProjectorTrainingExerciseBase](https://github.com/phrack/ShootOFF/blob/master/src/main/java/com/shootoff/plugins/ProjectorTrainingExerciseBase.java)

If your exercise is intended to be used regardless of how the user is practicing with ShootOFF, it should extend `com.shootoff.plugins.TrainingExerciseBase` -- these are known as _standard plugins_. If the exercise is intended to only work on the [[projector arena|Using-the-Projector-Arena]] it should extend `com.shootoff.plugins.ProjectorTrainingExerciseBase` -- these are known as _projector-only plugins_. 

**Regardless of the type of exercise you are creating, it must implement `com.shootoff.plygins.TrainingExercise` otherwise it cannot be used by ShootOFF**

The current implementation of the `com.shootoff.plugins.TrainingExercise` interface is available here:

[com.shootoff.plugins.TrainingExercise](https://github.com/phrack/ShootOFF/blob/master/src/main/java/com/shootoff/plugins/TrainingExercise.java)

Please carefully read the javadoc comments for each method your exercise must implement.

## Packaging and Using Modular Training Exercises

Exercises should be self-contained a single [jar file](https://en.wikipedia.org/wiki/JAR_%28file_format%29). ShootOFF will only recognize the jar as a plugin if it is contains a configuration file named `shootoff.xml` as the root of the jar file. Here is an example shootoff.xml file:

`<?xml version="1.0" encoding="UTF-8"?>
<shootoffExercise exerciseClass="com.shootoff.plugins.ShotScore" />`

At this time, there is only one interesting parameter to configure: the `exerciseClass`. The `exerciseClass` is essentially your exercises main class. This is the class that implements `com.shootoff.plugins.TrainingExercise` and contains the most important event-processing methods for any exercise.

To register your training exercise, copy the jar file into `${shootoff.home}/exercises` (create the folder if it doesn't already exist). ShootOFF will detect the new jar file and will automatically register the exercise and add it to the training menu if it's a valid ShootOFF exercise. You can unregister an exercise by deleting the jar file, in which case ShootOFF will de-active it if it is enabled and will remove it from the training menu.

You can view example training exercise jar files in src/test/exercises. Aside from Unknown.jar, which is not a valid ShootOFF exercise, the rest are copies of default exercises implemented as modular exercises.