Using the RaspberryPI we are going to simulate the main controller for the commercial Alarm Systems.
The project will be separate in the next parts:
* The External **433Mhz Sensors** & Internal RaspberryPI **433Mhz receptor**
* The **Database (Sqlite3)**
* The **WebServer** listening on :80 based on Javascript and HTML static files
* The **API Server** listening on :8080 based on Golang Gorilla 
* The **433Mhz.py daemon** in order to discover the sensor events
* The **DiscoverCodes** utility based on the 433Mhz.py daemon like an external utility to add new sensors in the future
* Also, the **Android app** is out of the scope of this project, but obviously, you could create easily using the WebServer and an online app android generator.

![](https://docs.google.com/drawings/d/e/2PACX-1vSxzg6OLGbyxjXxP54MMr0po0rcLLyttqWdab0hZ7DrKF-3bMumbGBElMCV9V051x_aeB14hpGYq7LA/pub?w=480&h=360)