## Overview 

There have been many requests from the community for improved downloading of OpenStreetMap (OSM) data through the Humanitarian OpenStreetMap Team (HOT) Export Tool. A generous grant from the Hewlett Foundation has now provided funding making it possible to develop and re-write the tool in Python following the Django framework in order to address key issues identified and listed in the [hot-exports](https://github.com/hotosm/hot-exports/issues?q=is%3Aopen+is%3Aissue+label%3Amust) repository. 


## Deliverables

### GitHub Issues That Will Be Addressed
* Redesign the User Interface (UI) [#68](https://github.com/hotosm/hot-exports/issues/68)[#14](https://github.com/hotosm/hot-exports/issues/14)   
* Allow individual file formats to be selected [#78](https://github.com/hotosm/hot-exports/issues/78)
* Add OSMAnd .obf file format [#77](https://github.com/hotosm/hot-exports/issues/77)
* Garmin file format export is empty [#65](https://github.com/hotosm/hot-exports/issues/65)
* Provide projection options, or default to EPSG: 4326 [#80](https://github.com/hotosm/hot-exports/issues/80)[#76](https://github.com/hotosm/hot-exports/issues/76)
* Include status bar displaying uploading progress[#74](https://github.com/hotosm/hot-exports/issues/74)[#83](https://github.com/hotosm/hot-exports/issues/83)[#75](https://github.com/hotosm/hot-exports/issues/75)

### Additional Service Enhancements
* Improve user help documentation 
* Rebuild the service on the HOT server
* Provide more server space

### GitHub Issues Hopefully We Can Address
* Exports search using geospatial function with a bounding box [#36](https://github.com/hotosm/hot-exports/issues/36).
* Put interface translation into Transifex workflow [#67](https://github.com/hotosm/hot-exports/issues/67)

### GitHub Issues Automatically Addressed
* Links to pages that do not exist [#88](https://github.com/hotosm/hot-exports/issues/88)
* Whether or not default tags checkbox is selected, all columns are provided [#82](https://github.com/hotosm/hot-exports/issues/82)
* Better organisation of presets
[#58](https://github.com/hotosm/hot-exports/issues/58)


## Update Reports

[8th June 2015](https://docs.google.com/document/d/1i-hKIKconoQCfDLCbYpKW_n8a5TdPFqE4FM3UOhOZZ8/edit?usp=sharing)

## Architecture

![Diagram](wiki/images/architecture.png)


## Timeline

![Timeline 1](wiki/images/timeline_revised.png)
![Timeline 2](wiki/images/timeline_revised2.png)
