### Hardware
                
* Raspberry Pi 4
* AS608 Fingerprint sensor
* Relay
* Breadboard
* Solenoid lock


### Software dependent environment
WiringPi
* `git clone https://github.com/WiringPi/WiringPi.git`
* Then go to the wiringpi folder`./build`
* If no permission please type `sudo chmod 777 build` in your terminal and than `./build`

CppThread

* The CppThread folder contains CppThread Interface, which is a reference cite from the origin Github repository <https://github.com/berndporr/cppThread> authorized by professor Bernd Porr. 
* You only need to git clone the CppThread.h file to get the Interface. 
* Copy the link below to download the whole CppThread folder with an example.
```
$ git clone https://github.com/berndporr/cppThread
```
QT5

```
$ sudo apt-get install qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools qtcreator
```


QT Creator(optional)

### Software Execution
* If you have Qt Creator, open the .pro file in the project to build and run.
* Or if you do not have QT Creactor. Run with the command lines below in a terminal to compile.
```
$ qmake ~/poject_GUI/finger.pro -o ~/tmp_path/
$ make --directory=~/tmp_path/
$ cd tmp_path
$ ./finger
```





