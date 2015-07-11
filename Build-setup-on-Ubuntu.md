This is a quick rundown of building on Ubuntu.

Install java 8

>     sudo add-apt-repository ppa:webupd8team/java
>     sudo apt-get update
>     sudo apt-get install oracle-java8-installer
>     sudo apt-get install oracle-java8-set-default

Download [e(fx)clipse](http://efxclipse.bestsolution.at) and extract it

Download ShootOFF

> git clone https://github.com/phrack/ShootOFF.git

Install gradle

> sudo apt-get install gradle

In the ShootOFF directory, build the eclipse project

> gradle eclipse

Import the project into Eclipse using Import -> Existing Projects into Workspace

### **CRITICAL: In the project properties under Java compiler, change the compliance level to 1.8**

You can now run or debug ShootOFF in eclipse