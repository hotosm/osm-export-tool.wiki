## Introduction

The redesign of the HOT Export Tool UI is aimed at making it much easier for users to navigate the available functions, through a fluid and instinctive process, with the guidance of better help documentation. 

The style, colour scheme and layout takes its inspiration from that of the [HOT Tasking Manager](http://tasks.hotosm.org/) and [HOT website](http://hotosm.org/) to maintain continuity between the three platforms as well as provide familiarity for users making it easier for them to use. 

A previous redesign of the UI was done at State of the Map last year, which can be found on the Export Tool Version 1 GitHub repository as [issue #68](https://github.com/hotosm/hot-exports/issues/68). This was also taken into account and factored into the design. 

## Overview

The [UI mock-up](https://moqups.com/Arvst/4GrXLm9E)is split into three main sections:

1. Creating a New Export
2. Stored Existing Exports
3. Stored Configuration Files

**Note:** This is still a rough design with some of the details not yet included, such as complete help documentation and pop-up information boxes.


### Creating a New Export

* To create a new export the user must login/register. 
Once logged in the user will be directed to the homepage to create an export.

* The new layout works as a sort of wizard, taking the user through a number of tabs they must complete in order to be able to create an export:

1. **Describe Export:** Enter the name, description and event of the export you wish to create, and select the area on the map (right section) and click 'Next'.

2. **Export Formats:** Select one or more File Format for your export and click 'Next'.

3. **Export Features:** Select OSM/HDM tags from a tree structure (which will have visual icons) to export specific features and click 'Next'.

4. **Configuration File:** Upload a configuration file to use for the export by entering name, choosing a file and selecting the type (Presets, SQL Transforms or Translations). Click ‘Next’.

5. **Export Summary:** This section is an overview of your export features and saving options, which once confirmed the user can click on 'Create Export' which runs the job.

* The user will then be redirected to a status page that lists the details of the export and the history of its runs.


### Stored Existing Exports

* A user does not need to have an account or be logged in to access existing HOT exports, which can be viewed and searched from the ‘Exports’ page. 

* There is several options to filter the exports:

1. **Search Box:** Enter text to filter the Name, Event or Description.

2. **Start Date/End Date:** Select dates to filter based on when it was created.

3. **Interactive Map:** The map on the right side highlights the filtered exports with bounding boxes, which works both ways, allowing the user to select a bounding box area to filter the exports.

* The 'My Exports' tab at the bottom of the page lets the user view their own exports if they are logged in. 

* The ‘Next Page’ button allows the user to move on to the next results of exports.

### Stored Configuration Files

* A user does not need to have an account or be logged in to access configuration files, which can be viewed and searched from the ‘Store’ page. 

* There is several options to filter the available configuration files:

1. **Search Box:** Enter text to filter the Name or Description.

2. **Start Date/End Date:** Select dates to filter based on when it was created.

3. **File Type:** This drop down option lets the user select either a Preset, SQL Transform or Language Translation file.

* The 'My Configuration Files' tab at the bottom of the page lets the user view their own files if they are logged in. 

* The ‘Next Page’ button allows the user to move on to the next results of configuration files.