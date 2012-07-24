**Add City, State, Zip**  
We currently only have one Address line and submitters are not always including the city and state so we need to add those fields.

**Marker Cluster**  
Several Companies share the same address and currently the markers are overlapping.
Info on Google Maps [MarkerClusterer MarkerClustererPlus](http://code.google.com/p/google-maps-utility-library-v3/wiki/Libraries)

**Outline LA County**  
So there isn't any confusion, let's add a gray outline around LA County.
Example is here [LA County](http://www.zipmap.net/California/Los_Angeles_County.htm)

**Update Geocoding**  
We are seeing some issues with geocoding when a submitter inputs a strange character in the address field. Attempt to geocode the provided address BEFORE inserting it, checking for errors first.

**Uber Represent Map**  
As other cities add their Represent Maps we should figure out a way to concatenate them into a giant big map.

**World Map with Links to RepX Maps**  
- Add a second tab "Other Cities" 
- Add markers to each city and a link to their map 

**New Categories**  
Consulting (Done)  
Hiring (Tara is getting info from jobvite API)

**Raw Map**  
A secondary map /raw is created where all company submissions are auto-accepted. The main map remains as individually reviewed before accepted.

**Communication/Chat**  
So people can instigate/discuss companies/other topics (c/o Eric Nakagawa)  

**Feed for Updates**  
An RSS feed or a (separate) Twitter account to follow updates and additions to the list. (c/o Shane Becker)  

**Export List**  
Export List of Name, Location, Description (c/o Ashley Wysocki)  

_**Add "Made With RepresentMap" to Sidebar**  _
_Add a link on the represent.la map sidebar to this github_
- Done

_**Add marker icons to the left of each category**_
_Boston Founded added the marker icons to the sidebar and it looks nice. Only modification would be to make them slightly smaller and to the left of the category names._
- Done

_**Mobile**  _
_Android - there have been reports that the map doesn't display on Android Phones. Sounds like something needs to be implemented so the map displays.  _
_FIXED 06/09/12 iOS - works great on iPad but the right nav doesn't display on iPhone. Can we implement it in Landscape mode?_
- Done - going to avoid landscape mode and just offer up the basic map on mobile for now.

_**Search**  _
_Ability to search for companies by name_
- Done

_**List Companies by Category**  _
_When you click on a category, display the list of companies in ABC order._
- Done

_**Admin Page**  _
_Working directly in the DB to fix entries and approve them is not super fun._
- Done