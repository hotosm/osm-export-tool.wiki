## Overview

The redeveloped HOT Export Tool was released LIVE on the 6th October 2015. Please login to the [site](https://export.hotosm.org/en/) with your OSM username and explore some of the new functionality, such as the use of [Nominatim] (http://wiki.openstreetmap.org/wiki/Nominatim) to search for areas of interest and the [Tree Tag](http://export.hotosm.org/en/help/features#tree) to select specific features for export. 

A full list of new functionality and the changes between the old and new tool can be found below. Please continue to test the site and help us iron out any bugs we may have missed. Similarly please add any feature requests or enhancements you feel would greatly improve the HOT Export Tool to the GitHub repository [issues](https://github.com/hotosm/osm-export-tool2/issues). We would just like to say thank you to the whole community for their feedback and support.

Most importantly the redevelopment of the HOT Export Tool would not of been possible without the generous grant from the Hewlett Foundation. So we would just like to acknowledge their support here, which made it possible to hire [Brian O'Hare](https://github.com/bjohare) the developer and [Mhairi O'Hara](https://github.com/mataharimhairi) the project manager. Thank you as well to [Arushi Vashist](https://github.com/arushivashist), our Outreachy intern who assisted with numerous aspects of the redevelopment and [Dražen Odobašić](https://github.com/dodobas) our systems administrator who helped launch the live site.  

## Version Changes

There are some key changes that have been made between the original Export Tool and the redevelopment in the aim to make the tool easier to use, more efficient and provide the user with the main functionality to export their required OSM data in a number of requested file formats. The changes were made based on the results of a user survey and are listed below:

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
* Select area
_- Search area by place name or coordinates_

_- Zoom to selection_

_- Reset map_

_- Map scale bar_

* Export details
_- Coordinates of selected area (double check the right location and can line up a following export easier)_
_- Size of area exported_
_- List of feature tags selected (to check before re-running)_

* Export Options
_- Publish loaded preset publicly_
_- Save feature selection privately_
_- Publish feature selection publicly_
_- Publish export publicly_

**File Formats**

Added:
* Esri .SHP (Thematic Layers - splits data into individual point, polyline and polygon feature tables)
* Garmin .MAP
* OsmAnd .OBF

**Feature Selection**

Added:
* Tree Tag Structure
_- Option of HDM and OSM data model_
_- Expand branches and select individual feature tags_
_- Save selection as XML preset file_

Removed:

* Visual Tag Chooser

**Configuration Files**

Removed:
* Schema Transform 
* Language Translation

**Exports**  

Added:
* Filtering Options
_- Keyword_
_- Start and End Date_
_- Private versus Public_
_- Interactive Map_

**Presets**  

Added:
* Filtering Options
_- Keyword_
_- Start and End Date_
_- Private versus Public_

### Testing Areas

Being open source, we would greatly appreciate the communities input into testing the site during its Beta release. Overall testing of the site will be extremely beneficial, but there are some key areas we would like to request your assistance on:

**Browsers Compatibility**

Thorough testing is required to ensure that the new site works well with multiple browsers, devices and platforms.

* Chrome
* Mozilla
* Safari
* Explorer
* Opera 

**Platform Compatibility**
* Desktops
* Tablets
* Smart Phones

**Internationalisation**

The idea is to have the website translated into as many languages as possible so that the tool can be used around the world. As we are connecting the site to Transifex to enable the crowd-sourcing of translating, it would be highly beneficial for this to be tested during the Alpha phase to ensure that we have this set up correctly.

**Help Documentation**

Please highlight if any of the help documentation does not make sense, or you feel that we could elaborate on some areas to assist the users with navigation and use of the tool. Do note that the documentation is being finalised over the next couple of days as the site functionality is now set for the Live release. Additional screen grabs will be added to appropriate sections in the help documentation to visually guide users. 

**Export Creation**

Finally and most importantly is the testing of creating new exports and ensuring that the data downloaded is correct. Please also check that the new export is saved correctly depending on whether you choose to save it 'Privately' or publish it 'Publicly' for everyone to use. Similarly please check this is also working for the creation of presets when using the Tree Tag Structure on the 'Select Features' tab or when uploading or selecting a preset file on the 'Select Preset' tab.

### Common Questions

This is where answers to questions presented by the community during the Beta phase will be kept to ensure that everyone is up-to-date on the discussion surrounding the release. This also serves to reduce the amount of duplicated questions, as time will be limited during this period for response due to work being carried out to address GitHub issues.