## Overview 

There have been many requests from the community for improved downloading of OpenStreetMap (OSM) data through the Humanitarian OpenStreetMap Team (HOT) Export Tool. A generous grant from the Hewlett Foundation has now provided funding making it possible to develop and re-write the tool in Python following the Django framework in order to address key issues identified and listed in the [hot-exports](https://github.com/hotosm/hot-exports/issues?q=is%3Aopen+is%3Aissue+label%3Amust) repository. 

[GitHub Issue Waffle Board](https://waffle.io/hotosm/osm-export-tool2)

## Deliverables

### Service Enhancements
* Improve user help documentation 
* Rebuild the service on the HOT server
* Provide more server space

### GitHub Issues

#### Must Address
* Redesign the User Interface (UI) [#88](https://github.com/hotosm/hot-exports/issues/88) [#68](https://github.com/hotosm/hot-exports/issues/68) [#58](https://github.com/hotosm/hot-exports/issues/58) [#14](https://github.com/hotosm/hot-exports/issues/14)   
* Allow individual file formats to be selected [#78](https://github.com/hotosm/hot-exports/issues/78)
* Add OSMAnd .obf file format [#77](https://github.com/hotosm/hot-exports/issues/77)
* Garmin file format export is empty [#65](https://github.com/hotosm/hot-exports/issues/65)
* Provide projection options, or default to EPSG: 4326 [#80](https://github.com/hotosm/hot-exports/issues/80) [#76](https://github.com/hotosm/hot-exports/issues/76)
* Include status bar displaying uploading progress [#74](https://github.com/hotosm/hot-exports/issues/74) [#83](https://github.com/hotosm/hot-exports/issues/83) [#75](https://github.com/hotosm/hot-exports/issues/75)

#### Likely to Address
* Exports search using geospatial function with a bounding box [#36](https://github.com/hotosm/hot-exports/issues/36).
* Put interface translation into Transifex workflow [#67](https://github.com/hotosm/hot-exports/issues/67)


## Update Reports

[Week 1 + 2 (30th May 2015)](https://docs.google.com/document/d/1To4bDT2KRLfuJt1X852AxeIPbI6TGP-GJcpF_Qe32DU/edit?usp=sharing)

[Week 3 (5th June 2015)](https://docs.google.com/document/d/1K2GnP8VHySTPwGnRCUVvJgExOlUqMLvgz6sDFC5edDg/edit?usp=sharing)

[Week 4 (12th June 2015)](https://docs.google.com/document/d/1H7josr-IsmSlbSyKw4OLoo9isPnvHiW77Xwb4c0M7xw/edit?usp=sharing)

[Week 5 (19th June 2015)](https://docs.google.com/document/d/1PJovv5XHuoTEHeKISpl8jqq-Rl7o51Ya_j9PLCcmOgw/edit?usp=sharing)

[Week 6 (26th June 2015)](https://docs.google.com/document/d/1WDTlii7rPky4WEgL4gWowYIVRBKLV9bKAFCisZgtcUw/edit?usp=sharing)

Week 7 (Holiday)

[Week 8 + 9 (17th July 2015)](https://docs.google.com/document/d/1-GvoblA6I5_JRi4rbIuizrSAdqfT-fkk8l8f0NqQDGo/edit?usp=sharing)

[Week 10 (26th July 2015)](https://docs.google.com/document/d/1HpOxJS9X2HvmQgvPoB2DytUY6V32vzYzY4JaQsfyybU/edit?usp=sharing)

[Week 11 (31st July 2015)](https://docs.google.com/document/d/1gSHIw7rQa8lrj_yT6Dt_T5cRuWHKFBsqt9SP_56E0HA/edit?usp=sharing)

Week 12 (Holiday)

[Week 13 (16th August 2015)](https://docs.google.com/document/d/1J14uAlvAqVZ1iCFFvBpO56Pz6Ldwwtom2eVGW2irIwE/edit?usp=sharing)

[Week 14 (23rd August 2015)](https://docs.google.com/document/d/1R0lF6oj5igHU6Nfao51fbCjC0yzfM95jMdfDylmIEBE/edit?usp=sharing)

[Week 15 (30th August 2015)] (https://docs.google.com/document/d/142v0ty3CsNlMZqG_XSBcT9LAvV415IfOcaiigcm2t5k/edit?usp=sharing)

[Week 16 (6th September 2015)](https://docs.google.com/document/d/1v_4nqcgK7kfxpnGyCOXY0l_KyAlVL4PNjamf02z4yAM/edit?usp=sharing) 

[Week 17 (16th September 2015)](https://docs.google.com/document/d/1dsxYGlGUKSOAFwGWQAwgY59YUGrTF87PcSInkCi7jVw/edit?usp=sharing) 

[Week 18 (20th September 2015)](https://docs.google.com/document/d/1pa_e323LVH-CzmUerYpvff3YzvVs-g9JdNwDxV7XWUw/edit?usp=sharing) 

## Architecture

![Diagram](wiki/images/architecture.png)


## Timeline

![Timeline 1](wiki/images/timeline_revised.png)
![Timeline 2](wiki/images/timeline_revised2.png)