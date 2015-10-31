# Station Settings
To set your station up, click on the settings tab at the top of the window.  Here you will enter your callsign, ssid without a '-', the number of minutes you want stations to show up on the map, your station's latitude and longitude, and your station's icon.

**Set your station coordinates via the map** by right clicking the map where your station is located.  
You may set your station's coordinates by going to the map and right clicking.  A menu will pop up, click "Set my station position to here".

# Connection Settings
To add or edit connections to a JavAPRS, APRSC, AGWPE, or Dire Wolf, click on the settings tab, then on the connections sub tab.

To add a new connection, click the new connection button, select the connection type, and fill out the connection information.

To edit the connection, click on one of the existing connection names.  A panel will expand displaying more information about the connection.  Click the edit button at the bottom of that panel.

## APRS-IS Connections
For help setting up a filter, please see these two guides: [http://www.aprs-is.net/javaprsfilter.aspx](http://www.aprs-is.net/javaprsfilter.aspx) [http://wa8lmf.net/aprs/JAVaprsFilters.htm](http://wa8lmf.net/aprs/JAVaprsFilters.htm).  Do not include the word "filter" as the application will include that for you.

## TNC Support
Due to our lack of equipment to test with, APRSViewJS is only known to work with 2 sound card TNCs:
* [AGWPE](http://www.sv2agw.com/downloads/)
* [Dire Wolf](http://www.sv2agw.com/downloads/)

Both of these use the AGWPE data connection type and can be used interchangeably without additional configuration.

# Sending Data
## Position Packets
## Messaging
* Sending the messages
  * Messaging does not support requesting acknowledgement nor auto resend at this time.  When sending a message, you can request an acknowledgement by appending a '{' along with a message number.

* Ack Messages
  * APRSViewJS WILL automatically acknowledge messages sent to your station.
  * In the messages tab, messages that have been sent, but no ack was sent by the destination station appear as red.  Ack'ed messages will turn green 

# UI
## Maps
* To access maps offline, you must first store them by selecting the base map you want accessible, pan and zoom through all tiles and layers you will need.  While admittedly annoying, this prevents excessive storage requirements by storing only what you need.

# Raspberry Pi 2 Tips
* Yes, this is very buggy on a Raspberry Pi, there is probably nothing that can be done to fix this until NW better supports ARM processors.
* Yes, running this on a Raspberry Pi can be a very frustrating endeavor.
  * While not all features currently work or using them may cause crashes, try the Optimization branch, performance is much better and has proven more stable for the Raspberry Pi as this branch was designed to minimize bugs and maximize performance.
  * DO NOT try zooming in on a map until the Latitude down in the lower left hand corner starts reading properly - this is very annoying!
    * If you are going to zoom in our out, clear all stations before doing so.
    * Crashes when zooming may have to do with trails, but this has not been confirmed.
  * Use very small radius filter when connecting to JavAPRS-IS or APRSC servers.
  * Use heavy filtering
  * Set your map at the zoom level you want and leave it!  It's actually pretty stable this way.
* Bug reports will most likely immediately tagged as will not fix.
* The testing unit runs Ubuntu Mate, pushing a 24" monitor, 1Ghz overclock/overvolt using these [instructions](http://haydenjames.io/raspberry-pi-2-overclock/).  The gpu_mem settings greatly improve stability.
  * Please use caution when over clocking, make sure adequate cooling is in place.
  * Over clocking can destroy your equipment if not done properly or over done.
  * This can also void your warranty!
  * Make sure you have a beefy power adapter! (I use a powered hub)