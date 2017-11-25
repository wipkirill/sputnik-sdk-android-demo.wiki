##Loading graphs
Before using any routing calls one has to load a graph. Please note that the map file has to have routing feature.
```java
Sputnik.loadGraph(mapInfo.getMapFileName(), SputnikConsts.MAP_TYPE_OSM, new BasicCallback() {
        @Override
        public void done(SputnikException e) {
            if(e == null) {
            // ready for routing
            } else {
                e.printStackTrace();
            }
            testRouting();
        }
});
```
##Listing of loaded graphs
```java
Sputnik.getLoadedGraphs(SputnikConsts.MAP_TYPE_OSM, new GetCallback<GraphList>() {
    @Override
    public void done(GraphList graphList, SputnikException e) {
        if(e == null) {
            Log.v("DEBUG", graphList.getGraphs().toString());
        } else {
            e.printStackTrace();
        }
    }
});
```
##Nearest node

##Obtaining a routing query object
```java
RouteQuery r = Sputnik.getRouteQuery(mapName_, SputnikConsts.MAP_TYPE_OSM);
r.addWayPoint(new LatLon(49.2367,6.9988));
r.addWayPoint(new LatLon(49.2372,6.9969));
r.find(new GetCallback<RouteResponse>() {
    @Override
    public void done(RouteResponse routeResponse, SputnikException e) {
        Log.v("[DEBUG]", "Routing ok");
    }
});
```

##Routing

```java
RouteQuery r = Sputnik.getRouteQuery(mapName_, SputnikConsts.MAP_TYPE_OSM);
r.addWayPoint(new LatLon(49.2367,6.9988));
r.addWayPoint(new LatLon(49.2372,6.9969));
r.find(new GetCallback<RouteResponse>() {
    @Override
    public void done(RouteResponse routeResponse, SputnikException e) {
         Log.v("[DEBUG]", "Routing ok");
    }
});
```
##Unloading graphs