This article is a tutorial for connecting to the roboRIO using [NetworkManager](https://en.wikipedia.org/wiki/NetworkManager). NetworkManager is wireless connection management tool for Linux and other Unix-like operating systems. The following was tested on Debian 9 (Stretch), and is reported to work on Ubuntu. Other operating systems *should* work if you have your regular wireless setup already working with NetworkManager.

Initial Configuration
---
Click on the NetworkManager applet in your system tray. Select the entry `ROBOCKETS-3-PC_Network`. When prompted, enter the password. You can get this from another team member. The connection will likely fail. Don't worry.

Get to the Settings Menu
---
Right click on the applet and click on the "Edit Connections" button.

Apply the Proper Settings
---
| Screenshot| Explanation |
|-----------|-------------|
| ![Screenshot](http://i.imgur.com/cm4Ax8f.png) | In the General tab, uncheck "All users may connect to this network" because it will cause you lots of headaches when the router starts acting up |
| ![Screenshot](http://i.imgur.com/HQtNFh3.png) | In the WiFi Security tab, make sure that the "Security" option is set to "WPA & WPA2 Personal" |
| ![Screenshot](http://i.imgur.com/7GzCgNi.png) | In the IPv4 settings tab, set the "Method" option to "Link-Local Only" |
| ![Screenshot](http://i.imgur.com/NEyO0Z8.png) | In the IPv6 Settings tab, set the "Method" option to "Ignore" |

Click the save button once you have finished.

Connecting
---
Click the applet and select `ROBOCKETS-3-PC_Network` from the menu of available WiFi networks that appear. It should think for a bit (indicated by the spinning circle) and then show you the connection bars upon success.

Testing
---
Open a web browser and attempt to visit [roborio-4761.local](http://roborio-4761.local). If you succeeded, it will either show you the roboRIO dashboard or a message telling you to install Microsoft Silverlight.