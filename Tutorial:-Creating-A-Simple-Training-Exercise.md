In this tutorial we will make a simple training exercise that walks users through an isometric exercise that strengthens arm and hand muscles that are important for accurately deploying a handgun. The complete version is located in a GitHub repository: https://github.com/phrack/ShootOFF-Pistol-Isometrics.

The following code is the standard skeleton code for any training exercise (although you should extend `ProjectorTrainingExerciseBase` if you are planning to make a projector exercise. We place this code in `com.shootoff.plugins.PistolIsometrics.java`. The overridden methods are declared in `com.shootoff.plugins.TrainingExercise`.

    package com.shootoff.plugins;

    import java.util.List;
    import java.util.Optional;

    import com.shootoff.camera.Shot;
    import com.shootoff.targets.TargetRegion;

    import javafx.scene.Group;

    public class PistolIsometrics extends TrainingExerciseBase implements TrainingExercise {
        @Override
        public ExerciseMetadata getInfo() {
            return null;
        }

        @Override
        public void init() {
		
        }

        @Override
        public void reset(List<Group> arg0) {

        }

        @Override
        public void shotListener(Shot arg0, Optional<TargetRegion> arg1) {

        }
    }

First, let's implement `getInfo` to collect information about this exercise including its name, version, author, and description. The name is used when adding the exercise to the Training menu in ShootOFF.

    @Override
    public ExerciseMetadata getInfo() {
        return new ExerciseMetadata("Pistol Isometrics", "1.0", "phrack",
            "This exercise walks you through hold exercises to strengthen "
                + "arm and hand muscles that help you shoot a pistol accurately.");
    }

Now that our code is complete, we need to create a metadata file that will appear at the root of our exercise's JAR file to tell ShootOFF which class implements the `TrainingExercise` interface. Create `shootoff.xml` in src/main/resources and set its contents to:

    <?xml version="1.0" encoding="UTF-8"?>
    <shootoffExercise exerciseClass="com.shootoff.plugins.PistolIsometrics" />

To create the JAR file run `gradle jar`. The JAR file will appear in build/lib. Place it in ShootOFF's `exercises` directory and start strengthening those muscles!