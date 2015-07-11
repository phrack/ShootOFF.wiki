This is a quick rundown of building on Ubuntu.

1. Install java 8

>     sudo add-apt-repository ppa:webupd8team/java
>     sudo apt-get update
>     sudo apt-get install oracle-java8-installer
>     sudo apt-get install oracle-java8-set-default

2. Download [e(fx)clipse](http://efxclipse.bestsolution.at) and extract it

3. Download ShootOFF

> git clone https://github.com/phrack/ShootOFF.git

4. Install gradle

> sudo apt-get install gradle

5. In the ShootOFF directory, build the eclipse project

> gradle eclipse

6. Import the project into Eclipse using Import -> Existing Projects into Workspace

7. **CRITICAL: In the project properties under Java compiler, change the compliance level to 1.8**

8. You can now run or debug ShootOFF in eclipse