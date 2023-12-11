## WebVTT as alternate to OHMS.xml

TIM can be used to create and edit WebVTT files, a format typically used for video subtitles. The [Aviary Platform](https://www.aviaryplatform.com/) can display WebVTT indexes composed in the [TIM Editor](https://github.com/cartograforce/tim/wiki/The-TIM-Workspace#The-TIM-Editor), and in hierarchical form. WebVTT is one of several ways to represent long-form audio/video content, like conference sessions, as described in the [Oral History Review](https://oralhistoryreview.org/lambert-ohi/) by [Douglas Lambert](https://orcid.org/0000-0003-3896-8685).

View a WebVTT index of an Oral History Association conference session below. **To experience a live-linked WebVTT index in Aviary, select “Index in WebVTT Format (with parent/child hierarchy)” under the Index menu [here](https://oralhistory.aviaryplatform.com/collections/1682/collection_resources/53215/index).**

![WebVTT in Aviary](https://github.com/cartograforce/TIM-Wiki-images/blob/78a2a12d0a88eb833937cc03e4f60ce15f331679/TIM-WebVTTIndex.png?raw=true)\
_Index in WebVTT format for a conference session from the [Oral History Association 2021 Annual Meeting](https://oralhistory.aviaryplatform.com/collection?)._

## WebVTT syntax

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

The WebVTT "caption" fields are used differently when displayed as an Aviary index. Entries use the same general architecture as for subtitles, but text placed in the "caption # / label" position above the timecodes is essentially a required field, used for each index point's **title**. Text below the timecodes for an Aviary index is secondary, an optional area for more detailed description.

```
WebVTT
(in Aviary)
[Title] (required)
hh.mm.ss.sss --> hh.mm.ss.sss
[Description] (secondary)
```

To **create a WebVTT hierarchical index in Aviary** like the example above, simply create time ranges for the "parents" that overlap subsequent time ranges. The top-tier/parent entries will appear in Aviary in bold type without timecodes, and the second-tier "children" appear indented with timecodes displayed. All entries are linked to the media timecodes, whether or not they display timecodes.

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

## Why WebVTT?

WebVTT can be optimal for indexing long-form audio/video content that is not oral history, and/or contains content that is otherwise not optimal for the OHMS.xml format. The OHMS.xml format has several fields available for indexing. WebVTT simplifies the options to include two timecode fields and two descriptive fields for each index point. Web VTT also has the hierarchical display option in Aviary, shown above. 

_Table: WebVTT syntax compared to OHMS.xml_

| Indexing Parameter | WebVTT syntax | OHMS.xml fields |
|-- | -- | -- |
|InPoint Timecode | hh.mm.ss.sss --> |time|
|OutPoint Timecode | --> hh.mm.ss.sss |  |
|Title of segment | Caption # / label | title|
|Description of segment | Caption text | synopsis|
|Keywords |   | keywords|
|Subjects |   | subjects|
|Transcript excerpt |   | partial_transcript|
|Location data |   | gpspoints|
|Links |   |hyperlinks|

## How to make a WebVTT in TIM

**To develop a WebVTT file in TIM, simply copy/paste an existing WebVTT file into the TIM Editor and use it as a template.** In the TIM Editor, one can hand-edit entries, copy/paste them, check timecodes and adjust or overwrite them with more refined ones, etc.

To **create a basic WebVTT file from scratch** in TIM, simply **apply the TIM markdown syntax** in a manner similar to creating an OHMS.xml file and export as a VTT file. The "OutPoints" for each timecode entry will automatically set to the InPoint of the subsequent entry, and any keywords or notes will be ignored. 


_Table: Mapping TIM markdown to WebVTT syntax._

| Indexing Parameter | TIM Markdown Element | TIM Notes View Markdown Format | Comments <br/>```Markdown Syntax Example```|
| ------------- | ------------- | ----------- | ----------- |
|InPoint Timecode |Segment Break|Single timecode, on its own line, no space before or after| ```[00:03:33]``` |
|OutPoint Timecode | (Next Segment Break) |     "     |     "     |
|Title of segment |Section Title |Single hashtag symbol followed by text| ```#Section Title ``` |
|Description of segment |Synopsis|Single right carat symbol followed by text| ```>Synopsis text block``` |
