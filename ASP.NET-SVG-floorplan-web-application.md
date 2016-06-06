You can see a [campus-map-building-floorplan demo at Kelpie College](http://www.kelpiecollege.org.uk/campus(PH)/building(OB)/floor(F0)).

The Global.asax file contains the routing for creating friendly URLs like:

>/campus(PH)/building(OB)/floor(F0)

where the ID values are passed inside the brackets.

At the top level is the [campus map](http://www.kelpiecollege.org.uk/campus/), which in my demo I have not connected to the routing (partly because I only have one campus so far). The SVG has to be inline in the HTML page, I think, otherwise the links around the building geometries will not work. Anyway, there is only one active building with a floorplan at time of writing: the Old Building.

So when that link is followed and you get to the ground-floor Floorplan (I skipped the building stage for simplicity), the ASP.NET page:

1. puts the parameters from the routing URL into variables;
2. defines that it wants "text/html" returned (as opposed to the other option "image/svg+xml"): that is, a whole HTML5 page is to be returned instead of just the SVG;
3. opens a database connection to run the SQL stored procedure dbo.usp_FloorplanSVG described elsewhere;
4. passes in the parameters;
5. reads the XML returned from the stored procedure and renders it directly to the asp.Xml control.

Note that SQL stored procedure is hard-coding the stylesheet links (which should be separated out) and dynamically generating basic navigation, so that a building with three floors will have a floorplan page with links to each floor (and to the campus above, again skipping the building page which logically would interpose, if I had anything interesting to show there).