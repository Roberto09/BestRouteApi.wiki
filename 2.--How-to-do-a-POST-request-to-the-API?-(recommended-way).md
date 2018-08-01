# In this section of the wiki you'll learn how to make a POST request to the api.  
POST requests, in this case, are going to be better for the client than using a GET request since the data sent to tha api is much more organized and much more understandable. However this DOES NOT mean that GET requests have lower performance than POST requests, in fact, they both have the same performance.

Before anything, lets take a look at a POST request to the API and the enpoint we are using:

**endpoint: regulardomainofsomeone.com/EntryPointOne/time/hierarchy/packages**
```json
{
	"points":
	[
		{
			"LatLng":"25.669122, -100.284095",
			"ArrivalTime": "31/07/2018 20:50:45",
			"Hierarchy" : 2,
			"PackageInfo" : "2,PU"
		},
		{
			"LatLng":"25.699910,-100.362560",
			"ArrivalTime": "31/07/2018 21:00:45",
			"Hierarchy" : 2,
			"PackageInfo" : "2,PU"
		},
	],
	"startPoint" : {
			"LatLng":"25.644726,-100.291025",
			"ArrivalTime": "31/07/2018 21:40:45",
			"Hierarchy" : 1,
			"PackageInfo" : "2,PU"
		},
	"endPoint" : {
			"LatLng":"25.657399, -100.256759",
			"ArrivalTime": "31/07/2018 22:58:45",
			"Hierarchy" : 4,
			"PackageInfo" : "2,PU"
		},
	"numberOfVehicles": 2,
	"timeZone" : "Etc/GMT+5",
	"vehicleCapacity" : 200
}
```

At first glance this looks a little complicated but don't worry, it isn't.  
  
### Endpoint 
Lets take a look at the endpoint to understand whats happening.
What we are doing here with the enfpoint is basically telling the api that we are going to send the information required to get the shortest path taking into account time windows, hierarchy of nodes and package weight.
In fact, out EntryPointOne is the one managing the rest of the path as you may've noticed if you read the source code. This means that, according to what parameters we want to send to the api so it can take it into account when generating the shortest route, we will have a different path. The options we have are:  
* /time
*/hierarchy
*/packages
  
Another example of a path of a request that only requires to take into account time windows and packages would be: regulardomainofsomeone.com/EntryPointOne/time/packages  
  
### The Json
Now that we have a little context lets take a look into the Json we sent to the api.
The first thing we see here is an array called "points" which contains 2 other json objects. This array can have as much "points" as you want. Here points define certain properties which are used to formulate the shortest path, these depend on your path and your needs, the only *mandator attribute* is *LatLng*.

**Point parameters required depending of path configuration:**
* **Time**  
The only point parameter needed when using the time path is the "Arrival Time" which is defined as  
*dd/MM/yyyy HH:mm:ss*  
This parameter defines which is the MAXIMUM time the vehicle should pass trough the node **starting at the time you made the request.**
* **Packages**  
The "PackageInfo" paramters is the most special one of these. However it's very simple to understant. Its important that you understand that there's only 2 categories for a package and those are: 'PU' and 'DE'.  
PU stands for _you guest it_ picks up.  
DE stands for delivers.  
The first part of the parameter simply is the package unities to pick up or deliver.  
* **Hierarchy**  
The "Hierarchy" parameters is very simple to understand but it's also very powerful. This parameter allows us to determine which nodes should be visited first and which nodes last. The nodes with the lowest hierarchy will be visited first. For instance if I have 8 nodes with the following hierarchies: _1,2,1,3,2,2,4,4_ they will be visited in the following order 1,1,2,2,2,3,4,4.  
Note: if 2 nodes have the same hierarchy this means that order of visit between them don't matter.  
  
### StartPoint and EndPoint  
The "startPoint" object and the "endPoint" object allow us to determine where our route/s should start and where they should end.  
Note: If one or both of them are not set then the first point in the "points" array will be set as default.  
This points both follow the same rules as the point objects inside the "points" array regarding the information required to calculate the shortest path.

### Point independent information
Now lets take a look into the 'standalone' information.  
Here we can see 3 parameters: "numberOfVehicles", "timeZone", "vehicleCapacity" and "routesMaxtime".  
Again, these are dependent on the path you choose for your request. Note, all this are optional since if they are not included they will be set to their default values. 
  
**Point independent parameters required depending of path configuration:**
* **Time**  
Two parameters may be included while using the time window path. These parameters are "timeZone" and "routesMaxTime".  
"timeZone" defines the timezone that should be used to make the calculations. If not included the default value will be GMT.  
"routesMaxTime" defines the maximum time **in seconds** a route can be in circulation before reaching the endpoint. If not included the default value is 1 Month.
* **Packages**  
The only package parameter that you may use is the "vehicleCapacity" parameter which allows you to set the maximum capacity in package unities your vehicle can carry in its route. The default value for "vehicleCapacity", if not included, is Long.MAX_VALUE. 
* **Hierarchy**  
Actually there's not any point independent parameter for hierarchy.  
  
Now, there's only one point independent parameter left, this isn't dependent on any path and it's also optional as well. This parameter is "numberOfVehicles" which tells us how many vehicles or, in other words routes, should be used for getting the shortest path. The default value for this parameter is 1.  
Note: if the shortest path is done with less than the assigned number of vehicles, the response will show you that the 'useless' vehicles will have a path from the startPoint directly to the endPoint.

### The Response
Take a look at the response section: