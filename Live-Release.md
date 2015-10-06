## Overview

The newly redeveloped HOT Export Tool was released LIVE on the 6th October 2015. Please login to the [site](https://export.hotosm.org/en/) with your OSM username and explore some of the new functionality, such as the use of [Nominatim] (http://wiki.openstreetmap.org/wiki/Nominatim) to search for areas of interest and the [Tree Tag](http://export.hotosm.org/en/help/features#tree) to select specific features for export. The old HOT Export Tool can still be accessed through the following [link](http://old-export.hotosm.org/).

### Special Thanks

The redevelopment of the HOT Export Tool would not of been possible without the generous grant of the Hewlett Foundation. So we would just like to acknowledge their support here, which made it possible to hire [Brian O'Hare](https://github.com/bjohare) the developer and [Mhairi O'Hara](https://github.com/mataharimhairi) the project manager. Thank you as well to [Arushi Vashist](https://github.com/arushivashist), our Outreachy intern who assisted with numerous aspects of the redevelopment and [Dražen Odobašić](https://github.com/dodobas) our systems administrator who helped launch the live site.  

## Testing and Feedback

The new tool went through a series of testing during the Alpha and Beta phase, but there is always room for improvement. Please continue to test the site and help us iron out any bugs we may have missed. Similarly please add any feature requests or enhancements you feel would greatly improve the HOT Export Tool to the GitHub repository [issues](https://github.com/hotosm/osm-export-tool2/issues). We would just like to say thank you to the whole community for their continued feedback and support.

### Help Documentation

Detailed [help documentation](http://export.hotosm.org/en/help) has been created and added to the site in order to help guide users through the various functionality offered as well as provide some insight into how the processes work. Please refer to this if you find yourself at a loss with some of the new features, although the new site has been developed to be intuitive so that hopefully you won't have to. 

## Version Changes

The changes made between the old and new HOT Export Tool were aimed at making the tool easier to use, more efficient and provide the user with the main functionality needed to export their OSM data in a number of geodata file formats. A full list of of the changes can be found below: 

**Data Updates**

Upgrade:
* New tool updates the OSM data every minute
* Old tool updated the OSM data on average between 10-15 minutes

**Login**

Added:
* Login with OSM username
* Register email address when first sign up (a download link is sent when export is complete)

**Create Export**

Added:

_Select Area_
- Search area by place name or coordinates
- Zoom to selection
- Reset map
- Map scale bar

_Export Details_
- Coordinates of selected area (double check the right location and can line up a following export easier)
- Size of area exported
- List of feature tags selected (to check before re-running)

_Export Options_
- Publish loaded preset publicly
- Save feature selection privately
- Publish feature selection publicly
- Publish export publicly

**File Formats**

Added:
* Esri .SHP (Thematic Layers - splits data into individual point, polyline and polygon feature tables)
* Garmin .MAP
* OsmAnd .OBF

**Feature Selection**

Added:

_Tree Tag Structure_
- Option of HDM and OSM data model
- Expand branches and select individual feature tags
- Save selection as XML preset file

Removed:

* Visual Tag Chooser

**Configuration Files**

Removed:
* Schema Transform 
* Language Translation

**Exports**  

Added:

_Filtering Options_
- Keyword
- Start and End Date
- Private versus Public
- Interactive Map

**Presets**  

Added:

_Filtering Options_
- Keyword
- Start and End Date
- Private versus Public