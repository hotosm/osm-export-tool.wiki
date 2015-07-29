## Overview 

A survey was conducted to gain insight into the usability of the current [HOT Export Tool](http://export.hotosm.org/). The questions presented were aimed at finding out more about the users, their overall experience using the tool, how applicable the functions are and suggestions for future enhancements. The results of the survey have been summarise below and have been used as guidance for the design of the new [Export Tool UI](https://github.com/hotosm/osm-export-tool2/wiki/UI-Mockup).


## Results

### Frequency of Use

* Most users have utilised the tool a few times as opposed to on a regular basis.

_Note: The aim of the UI redesign will try to make it easier for users to export so that they use it on a regular basis. A comment from survey said that they prefered to use other OSM export tools as they found them easier and more intuitive to use._

### Purpose of Use

* Most users have used the tool for mapping purposes with half of them creating exports in support of an Activation.

_Note: This was good to hear, as it is the main purpose of the tool. However we would like to make it usable by anyone looking to export OSM data as well as increase the user experience of those supporting activations._

### Experience of Use

_Very Difficult | Moderately Difficult | Average | Moderately Easy | Very Easy | Did Not Use_

**Overall Experience:**

* Most users found this average. 

**Create Export:**

* Most users found it moderately easy to select an area and preset file when creating an export.
* Most users found it moderately difficult or did not use the SQL Transform, Translation, Upload Configuration File and Visual Tag Chooser feature at all.

**Re-Run Export:**

* Most users found it moderately easy to find and re-run an existing export. 

### Feature Applicability:

* Most users found no need to use the Tag Transform feature.
* Most users found no need to use the Language Translation feature.
* Most users found no need to use the Upload Configuration File feature.
* The re-run feature has been used by most users at least a couple of times.

_Note: It is apparent and verifies assumptions we had regarding the usability of the tool. Most users found it easy enough to select an area and preset file when creating an export, but do not really use the SQL Transform, Translation, Upload Configuration or Visual Tag Chooser. In part this is due to not requiring them, but in some cases it is because the user did not know how to use them as they are confusing with a lack of help documentation_

### Feature Enhancement

**Tag Selection:**

* Most users agreed with the use of a tree structure to select specific feature tags for export most effective.
* Most users felt that the Visual Tag Chooser should be retired if all of its functions are embedded into the tree structure method for select feature tags.
* Most users agreed that having the following options would be effective:

1. Save the selection as a preset file and add it to the global store (can be accessed by everyone).
2. Save the selection as a preset file and add it to their personal store (only accessed by themselves).
3. If the user selects no to both options, than the tag selections will not be saved and are only used during that export session.
4. A naming convention that will allow filtering of the presets:

Area [ENTER TEXT] | Date [GENERATED AUTOMATICALLY] | Features [GENERATED AUTOMATICALLY] | Event [ENTER TEXT] | Description [ENTER TEXT] *Optional

_Note: As the Visual Tag Chooser was also listed as a function that was not really utilised, with one comment stating that they had been using the export tool for quite some time before they even realised it existed. One of the aims in the UI redesign is to provide the functionality of the Visual Tag Chooser built in as a step when creating a new export. Feature tags can be selected from the tree structure, but there will also be the option to load a preset or use an existing saved one._ 

### Function Requests

* Select the export area based on free-hand polygons or an uploaded geospatial file.
* Switch between presets saved and stored personally and those publicly.
* Provide OSM styling files for export formats (Basic, MapQuest and Humanitarian).
* Better help documentation.
