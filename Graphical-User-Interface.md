![scrot1](https://user-images.githubusercontent.com/54552684/182076273-514e2c36-f4f0-489b-8df3-ed02e9e1d910.png)

* Calendar
* Detect button
* Add New Finger button


## Calendar
* This calendar keep running in the main thread.
* You can check whatever the date you want at anytime, when the whole project is running.

## Detect button
* The Detect button opened a detect thread, which worked for detecting finger on the sensor or not. When the search() return false, meaning there is a new guy try to open the door, the the detect thread joined.

## Add New Finger button
* The Add button is available to click, then the add thread started, when Detect thread joined. This thread joined after add() return a value.


