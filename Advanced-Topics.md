## Settings  
The default Settings for TIM are shown in the figure below. All selections pertain to a particular browser application (e.g., Chrome, Firefox, etc.) and persist and between sessions/tabs.

![Settings screen shot](https://user-images.githubusercontent.com/44659242/235053047-cd044f7a-faa7-4172-8239-a581827e5d88.png)

_The default setting on the Settings menu panel in TIM_


**"Add timecode when copying transcript to Notes"**

When this setting is checked, text from the transcript panel that is copy/pasted to the TIM Editor “Notes” area will include the starting timecode associated with the text and appear as a general timecode. When the box is unchecked, only the text will be pasted. Note: Text must be in acceptable transcript formats such as WebVTT or SRT with timecodes included. 


**"Export Notes as Partial Transcript in OHMS XML"**

Any text between segment break timecodes that is not marked down will appear in TIM’s Preview tab in a field labeled Notes. When this setting is checked, Notes field contents will be assigned to the corresponding Partial Transcript field when exported as OHMS.xml. When unchecked, no data will appear in OHMS.xml Partial Transcript fields. Whether checked or unchecked, Notes field contents will appear in a column/field called “Notes” when exported to a CSV file.

**"Add sub-second timecodes"**

When this setting is checked, using the timecode shortcut keystroke will generate and display timecodes to the nearest milliseconds [hh:mm:ss.sss]. Note: This feature is untested and under certain conditions does not reflect millisecond precision but rather rounds down to the nearest second.

**"Skip forward and back increments (seconds)"**

The number entered will be the interval (in seconds) by which the media file will jump forward or backward when using the ctrl + [ and ctrl + ] keystrokes for navigation along the playbar/timeline.  

**"Interval between timecodes upon multi-timecode insertion (seconds)"**

The number entered will be the interval (in seconds) between timecodes when using the multi-timecode feature, i.e., generating 2 nearby timecodes by pressing ctrl + shift + j. 

## Creating and editing WebVTT files

TIM can be used to create and edit WebVTT files, a format typically used for video subtitles. The [Aviary Platform](https://www.aviaryplatform.com/) can display WebVTT indexes composed in the [TIM Editor], and in hierarchical form. WebVTT is one of several ways to represent long-form audio/video content, like conference sessions, as described in the [Oral History Review](https://oralhistoryreview.org/lambert-ohi/) by [Douglas Lambert](https://orcid.org/0000-0003-3896-8685).

View a WebVTT index of an [Oral History Association](https://oralhistory.org/) conference session below. Or, to experience a live-linked WebVTT index in Aviary, select “Index in WebVTT Format (with parent/child hierarchy)” under the Index menu [here](https://oralhistory.aviaryplatform.com/collections/1682/collection_resources/53215/index).

![WebVTT in Aviary](https://github.com/cartograforce/tim/blob/master/public/assets/04_WebVTTIndex.png)
_Index in WebVTT format for a conference session from the [Oral History Association 2021 Annual Meeting](https://oralhistory.aviaryplatform.com/collection?)._

### WebVTT syntax

WebVTT is written as a basic text file (saved as ".vtt") with a specific architecture, beginning with "WebVTT" as the first word on the first line. Time ranges for entries typically follow each other in sequence, with each entry separated by a paragraph break.

```
WebVTT

[Caption # / label] (optional)
hh.mm.ss.sss --> hh.mm.ss.sss
[Caption text] (primary description)

[Caption # / label] (optional)
hh.mm.ss.sss --> hh.mm.ss.sss
[Caption text] (primary description)

[Caption # / label] (optional)
...
```

WebVTT as an Aviary index is interpreted slightly differently. It has the same general architecture as for subtitles, but text placed in the "caption # / label" position above the timecodes is reserved for each index point's **title**--effectively a required field for an Aviary index. Text below the timecodes for an Aviary index is secondary, an optional area for more detailed description.
 
```
WebVTT
(in Aviary)

[Title] (required)
hh.mm.ss.sss --> hh.mm.ss.sss
[Description] (secondary)
```

To create a WebVTT hierarchical index in Aviary like the example above for an OHA 2021 [conference session](https://oralhistory.aviaryplatform.com/collections/1682/collection_resources/53215/index), simply create time ranges for the "parents" (will appear in bold type) that overlap subsequent time ranges. Those will appear as "children," indented with timecodes displayed. (All entries are linked to the media timecodes, whether or not they display timecodes.)

```
WEBVTT

Oral history timecode indexing and annotation: Decisions behind an emerging art
00:00:00.000 --> 00:06:30.001

Introduction
00:00:06.001 --> 00:00:30.000
Chair introduces session participants, gives indexing example, shares some Oral History Indexing (OHI) terminology: “time access” and “thematic access”

Roundtable Part 1: Indexing systems and basic practice
00:08:17.002 --> 00:39:00.001

Crispin Brooks: The Shoah Foundation Visual History Archive
00:08:39.000 --> 00:21:00.000

Joey Balfour: The Digital Collections of the National WWII Museum
00:21:20.500 --> 00:30:00.000

Doug Boyd: The Louie B. Nunn Center for Oral History; OHMS
00:29:38.000 --> 00:39:00.000

Roundtable Part 2: Evolution of your system and indexing methods
00:39:05.002 --> 00:59:00.001
```

### Why WebVTT?

WebVTT can be optimal for indexing long-form audio/video content that is not oral history, and/or contains content that is otherwise not optimal for the OHMS.xml format. The OHMS.xml format has several fields available for indexing. WebVTT simplifies the options to include only two timecode fields and two descriptive fields for each index point. Web VTT also has the hierarchical display option in Aviary, shown above. 

_Table: WebVTT syntax compared to OHMS.xml_

| Indexing Parameter | WebVTT syntax | OHMS.xml fields |
|-- | -- | -- |
|InPoint Timecode | hh.mm.ss.sss --> |time|
|OutPoint Timecode | --> hh.mm.ss.sss |  |
|Title of segment | Caption # / label | title|
|Description of segment | Caption text | synopsis|
|Keywords |   | keywords|
|Subjects |   | subjects|
|Transcript excerpt |   | partial_transcript|
|Location data |   | gpspoints|
|Links |   |hyperlinks|

### How to make a WebVTT in TIM

**To develop a WebVTT file in TIM, simply copy paste an existing WebVTT file into the TIM Editor and use it as a template.** In the TIM Editor, one can hand edit entries, copy/paste them, check timecodes and adjust or overwrite them with more refined ones, etc. For the [example above], the WebVTT file was created as a combination of editing/reducing an OHMS.xml index, adapting it to the WebVTT syntax, and loading it in to check aesthetics Aviary.  

To **create a basic WebVTT file from scratch** in TIM, simply **apply the TIM markdown syntax** in a manner similar to creating and OHMS.xml file. The "OutPoints" for each timecode entry will automatically set to the InPoint of the subsequent entry. 


_Table: Mapping TIM markdown to WebVTT syntax._

| Indexing Parameter | TIM Markdown Element | TIM Notes View Markdown Format | Comments <br/>```Markdown Syntax Example```|
| ------------- | ------------- | ----------- | ----------- |
|InPoint Timecode |Segment Break|Single timecode, on its own line, no space before or after| ```[00:03:33]``` |
|OutPoint Timecode | (Next Segment Break) |     "     |     "     |
|Title of segment |Section Title |Single hashtag symbol followed by text| ```#Section Title ``` |
|Description of segment |Synopsis|Single right carat symbol followed by text| ```>Synopsis text block``` |



## TIM via command line 

### Local Installation 
You can clone a copy of TIM and install and run it locally on a PC or mac using the following tools and instructions through the command line. (PC: run > cmd; Mac: via Terminal app)

Install the following prerequisite on your computer. 

* [Node Package Manager](https://www.npmjs.com/) (Run version 16 of Node.js)
* [Git](https://git-scm.com/)

In your command line terminal, navigate to a preferred directory for the local installation of the TIM repository. ($ = command line in the current directory, comments in pink)

Command snippet: Commands for TIM installation

```
# Clone the TIM repository
$ git clone https://github.com/cartograforce/tim.git 
# Go into the repository (i.e., into the new “tim” folder) 
$ cd tim 
# Install dependencies 
$ npm install--->
```

### Running the application

Before proceeding make sure that you have followed the installation steps above.

Command snippet: Command to run TIM application locally

```
# Within the tim directory, start the application 
$ npm start
```

This will run the application locally on your computer. Visit http://localhost:3000/ to view it in the browser.

## Structure of TIM’s JSON file

The code snippet below displays the structure of the TIM Project JSON, as exported from TIM for the “Interview with Steve Zahn” project. (For reference, the same indexed interview can be seen in OHMS, [here](https://nunncenter.net/ohms-spokedb/render.php?cachefile=2013oh132_ww401_ohm.xml).)

```
{
  "id": "f3e74d2e-7b17-4a0d-b318-9469b32d0e53",# Unqiue ID generated by Tim
  "title": "Interview with Steve Zahn", # The name that the project is saved as
  "url": "https://www.youtube.com/watch?v=gyJk1UfWrRs", # Video URL

# The notes array contains a dictionary for each line used in TIM Notes. Per dictionary, there is a field named 'children' and within that there is a field named 'text'. The contents of the corresponding TIM notes line is then mapped to the 'text' field.
  "notes": [
    {
      "children": [
        {
          "text": "[00:03:24]"
        }
      ]
    },
    {
      "children": [
        {
          "text": "# Moving to Kentucky"
        }
      ]
    },
    {
      "children": [
        {
          "text": ">Talks about meeting his wife Robyn Peterman and moving their family to Kentucky and his interest in Kentucky history."
        }
      ]
    },
    {
      "children": [
        {
          "text": ""
        }
      ]
    },
    {
      "children": [
        {
          "text": "**Historical markers** **Kentucky history**"
        }
      ]
    }
  ],


# The metadata array contains a dictionary for each index created in TIM Notes
  "metadata": [
    {
      "index": 0, # Index number
      "timecode": "00:03:24", # The timestamp of the index
      "time": 204, # Timestamp converted to the number of seconds

# List of all the lines used for this specific index. Each line gets stored in dictionary
      "lines": [
        {
          "index": 1, # Line index number
          "line": "# Moving to Kentucky", # Contents of the line
          "empty": false, # States whether the line is empty or not
          "timecodes": [], # Collects any timecodes recognized within the line
          "times": [],
          "matches": [],
          "keywords": [] # Collects any keywords recognized within the line
        },
        {
          "index": 2,
          "line": ">Talks about meeting his wife Robyn Peterman and moving their family to Kentucky and his interest in Kentucky history.",
          "empty": false,
          "timecodes": [],
          "times": [],
          "matches": [],
          "keywords": []
        },
        {
          "index": 3,
          "line": "",
          "empty": true,
          "timecodes": [],
          "times": [],
          "matches": [],
          "keywords": []
        },
        {
          "index": 4,
          "line": "**Historical markers** **Kentucky history**",
          "empty": false,
          "timecodes": [],
          "times": [],
          "matches": [],
          "keywords": [
            [
              "**Historical markers**",
              "",
              "**"
            ],
            [
              " **Kentucky history**",
              " ",
              "**"
            ]
          ]
        },
        {
          "index": 5,
          "line": "",
          "empty": true,
          "timecodes": [],
          "times": [],
          "matches": [],
          "keywords": []
        }
      ],
      "timecodes": [], # List of timecodes recognized within the index
      "title": "Moving to Kentucky", # Title field for this this specific index
      "synopsis": "Talks about meeting his wife Robyn Peterman and moving their family to Kentucky and his interest in Kentucky history.", # Synopsis field for this specific index
      "notes": "", # Any text within this specific index that is not using markup is stored as notes
      "keywords": "Historical markers, Kentucky history" # Keywords field for this specific index
    }
  ],
  "created": 1673560438173,
  "updated": 1673579715996
}
```
