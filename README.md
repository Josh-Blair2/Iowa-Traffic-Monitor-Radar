# Iowa-Traffic-Monitor-Radar

This is a dashbard showing the Iowa traffic radars in a readable format. See what the TMC (Traffic management center) sees.
check for slowdowns along your route when you're traveling through Iowa, or create your own traffic studies. 

In HTML format to run on just about any device that has a browser. This format was chosen to allow Home assistant to cast the webpage.

Shows functioning and down radars by region 
- using detected voltage technicians can tell is the radar is connected to the server but having possible power issues
- Shown IP's are from the main servers local config. they are not reachable on the internet, nor are they the IP of the Serial to ethernet
converter or the Houston Radar at the layer 2 switch.

Shows average speed and counts for each lane of traffic.

Speeds are color coded; Blue - over speed, Green - normal, Amber - slowdown, red - heavy slowdown speeds under 40MPH

FAQ

Q. Radar location is not exactly where google maps put the pin, why?

  A. Location data is based off information provided in the API. Sometimes it is the ITS Cabinet for the radar, 
Sometimes its the radar, Sometimes its just close

Q. Why would anyone use the logging function?

  A. Technicians may want it to verify a fix repair, or check when a site may be experiencing interference.
The public may want the function to verify road safety, petition for speed limit changes, or see how construction affect commutes.
