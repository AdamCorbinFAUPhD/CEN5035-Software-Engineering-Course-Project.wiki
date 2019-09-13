Welcome to the CEN5035-Software-Engineering-Course-Project wiki!

# Connectivity
Since this is supposed to be some kind of IOT project I think in a minimum we probably want to have a web server to be able to display info about the device and control any device that we want.
## Must haves
* Webserver hosted on the Pi
* The ability to view any sensor data from the website
* The ability to control and device that has an output
## Like to haves
* ?

# Tj bot companion 
From what I understand you can move the robot around around it probably has a camera a light and maybe a speaker? Looks like there are some sets of code we can use here https://github.com/ibmtjbot/tjbot/blob/master/recipes/README.md . Maybe we can say it to companion bought that will respond to different colors maybe different color cards. Like color postit notes. So we could probably use some kind of color detection from the camera which I'm sure they're a lot of resources out there to be able to do that shouldn't be too bad. maybe we can have some kind of response based off the LED or the speaker. Along those lines, if it's a companion maybe we can add a temperature sensor to it and some kind of response maybe with the LED or the movement of the bot to display whether it's cold or hot. From a testing perspective we probably could use hair dryer for hot maybe putting in the freezer for cold or cooler that's cold.
## Must haves
* Control the LED for a status purpose 
* Color detection from a camera
* Temp sensor
* Some kind of response from the arm depending on the put(from temp or color detection)
## Like to haves
* Respond to voice commands

# Security Sensor Kit project
For the project I was thinking maybe a smart alarm system using the motion sensor detect movement. When the sensor has been tripped maybe sending out text messages to alert the homeowner.  maybe there can be a reply back saying to ignore the detection.I don't think the kits have any cameras but maybe we can then have like a screenshot If we had a camera to show what the motion picked up. Maybe have some kind of buzzer if something gets triggered too. Maybe we have a keypad to disarm the alarms. This idea is pretty overkill but possibly the alarm system can be smart like a nest thermostat by looking at your calendar in as long as people feel on their calendar appropriately either shared color under multiple calendars you can kind of guess when the alarm system should be activated. another idea is to have voice activation and deactivation kinda like how you would take to an Alexa. Or maybe it actually connects up with an Alexa to communicate to the raspberry pi.
## Must haves
* Motion sensor to detect intruders
* Buzzer to scare off intruders
* Camera to capture when motion gets triggered. Store up on the cloud, send text to homeowner with link to image
## Like to haves
* Speaker to announce breakin, or movement detected
* Flashing LED to scare off intruders?
* Keypad to arm or disarm the alarm
* Smart alarm systems based off of Google Calendars 
* Request a reply from homewoner if they were the person who triggered the motion detection.


# Tj Bot Security
This idea is combining both the Security idea and TJ Bot Companion into be a TJ Bot Security system. You can probably take from the other sections. Maybe not include the color detection part though.
## Must haves
## Like to haves