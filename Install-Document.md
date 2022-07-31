#### Hardware
                
1. Raspberry Pi 4
2. AS608 Fingerprint sensor
3. Relay
4. Breadboard
5. Solenoid lock


#### Software dependent environment：
WiringPi
* `git clone https://github.com/WiringPi/WiringPi.git`
* Then go to the wiringpi folder`./build`
* If no permission please type `sudo chmod 777 build` in your terminal and than `./build`

QT5
* `sudo apt-get install qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools qtcreator`

QT Creator(optional)

#### Run the software：
* If you have qtcreator open the .pro file in the project to build and run.
* Compile and run in the terminal.
  *  `qmake ~/poject_GUI/finger.pro -o ~/tmp_path/`
  * `make --directory=~/tmp_path/`
  * `cd tmp_path`
  * `./finger`





