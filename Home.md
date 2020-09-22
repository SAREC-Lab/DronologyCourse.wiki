Welcome to the DronologyCourse wiki!

Visualizing Drone movements on map

**Step 1**: Add dependencies to run a web server.

> pip install simple-websocket-server

We are using this python package to create a light-weight server. The drones will broadcast their location to this server and the client (html) will listen it to update the location of markers on the map. 

Before running any of the python files, please run the server. 
go to the root directory (gettingstarted) in a terminal and run python [server.py](https://github.com/SAREC-Lab/DronologyCourse/blob/dronekit_gettingstarted/gettingstarted/server.py) . Do not close or write anything new in this terminal. 

***
**Step 2** : Run your drone-kit script in a separate terminal where one or more drones are flying. 
> Ex: python simple_goto.py

***

**Step 3** : Go to the webApp folder in the project director and open [map.html](https://github.com/SAREC-Lab/DronologyCourse/blob/dronekit_gettingstarted/gettingstarted/webApp/map.html) file in a browser. 

_Things to remember_: 
* Line3  [map.js](https://github.com/SAREC-Lab/DronologyCourse/blob/dronekit_gettingstarted/gettingstarted/webApp/map.js)
> number_drones = 2 (Replace it with the number of drones you are flying in step 2)

* Line 8 - 13
> var myLatLng = new google.maps.LatLng( 41.714469, -86.241786 )
>         myOptions = {
>             zoom: 4,
>             center: myLatLng,
>             mapTypeId: google.maps.MapTypeId.ROADMAP
>             }

> Make changes to manipulate the properties of the map such as center of the map, zoom level - increase value to zoom deeper.


> In the above code, 41.714469, -86.241786 coordinate is the center of the map and zoom level is 4. 
***


