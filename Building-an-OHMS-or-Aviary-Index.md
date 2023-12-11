## The OHMS Metadata Model

The [Oral History Media Synchronizer](https://www.oralhistoryonline.org/) (OHMS) is a web-based application for oral history archival management and features capabilities for multimedia display of synchronized transcripts and timecode indexes. OHMS operates around a particular metadata scheme (OHMS.xsd) and associated xml files (referred to as “OHMS.xml”) for storing and transferring all interview metadata. Instructions for creating a synchronized transcript in OHMS can be found in OHMS documentation at [oralhistoryonline.org](http://oralhistoryonline.org).

The **OHMS indexing module** allows users to index interviews one timecode entry at a time, and add 7-10 fields of metadata to each time point. Required fields include only establishing a **Timestamp** and composing a **Segment Title**. Additional fields, **Partial Transcript, Keywords, Subjects, Segment Synopsis** are commonly used, and **GPS** and **Hyperlink** data can also be added.

TIM can be used to populate up to 5 of the above OHMS.xml fields in its editing environment including:

1. **Timecode:** Establishes the beginning point of the segment.
2. **Title:** Short characterization of the indexed segment.
3. **Synopsis:** Space for an annotation, description, summary, etc. of the segment.
4. **Keywords:** Simple terms or phrases that summarize or represent the segment.
5. **Partial Transcript:** An *optional* field used by convention in **OHMS-style indexing** to transcribe the first few words of a segment for identification/confirmation purposes. This field can also be used for full-segment transcripts, or any form of text or notes helpful to the indexing process.

TIM can create its own OHMS.xml with OHMS metadata, which can then be moved to environments capable of editing or displaying an OHMS index. Such environments include the OHMS Studio found in Aviary, Aviary's own on-board index display platform (a paid service), or on any instance of an OHMS Viewer, whether stand alone or as part of an extension module to content management systems like CONTENTdm and Omeka. In OHMS Studio/Aviary, files can be brought in for viewing, for adding or editing metadata, or for proofing an index created in TIM. OHMS.xml files can also be edited as straight XML, a format editable as a text file.

## Markdown for OHMS.xml fields

TIM uses [markdown](https://www.markdownguide.org/getting-started/) language to establish the eventual metadata fields for an index. TIM’s markdown syntax is simple and does not require any programming knowledge or special training to use. Using markdown is akin to formatting elements of a Word document, like headings, figure labels or for emphasizing text in bold or italics. Markdown can be applied manually by an indexer in the TIM editor “Notes” area. See the screenshot of [Workspace Components](https://github.com/cartograforce/tim/The-TIM-Workspace#workspace-components) above.

The markdown syntax for 4 OHMS.xml fields includes:

1. **Segment Break Timecode:**  Isolate a **timecode on its own line** with no space before or after. It will appear enlarged and in bold.
2. **Title:** **Add a hashtag character “#”** at the beginning of a line. All the words entered after the hashtag on that line will be used as the title of the segment.
3. **Synopsis:** Add **the right arrow character, “>”,** at the beginning of a line or paragraph. All the words entered after a right arrow before the next hard carriage return will be used as the synopsis of the segment. A new > starts a new paragraph. 
4. **Keywords:** **Enclose** a keyword or list of keywords **with two asterisks, \*\*.**
5. **Partial Transcript:** Any text **not** marked down in the TIM editor is assigned by default to appear in the <u>Partial Transcript</u> field, viewable in the Preview option. If the appropriate option is checked in TIM settings, text that is not marked down on *any line or lines anywhere in between two Segment Break Timecodes* will be labeled and displayed as “Partial Transcript” for that timecode in OHMS or Aviary. (In OHMS, **Partial Transcript** data, if available, is displayed before the Segment Synopsis, in Aviary after.)

To use the same no-markdown “partial transcript” field as general notes, export the work as a CSV file instead of an XML (OHMS).

The figure below shows an example of a single segment of an oral history index, marked down using TIM’s markdown syntax in the TIM editor under the “Notes” text editing area:

![Markdown for four fields for a single timecode in Notes area](https://github.com/cartograforce/TIM-Wiki-images/blob/de3bbefe6dbdf43cfda8da0cec2f8246756fe219/TIM-markdown-formatting.png?raw=true)\
_Markdown for four fields for a single timecode point of an index in the TIM Editor Notes area._

The Figures below show how the fields marked down in TIM appear in OHMS and Aviary:

![Fields for an index marked down in TIM and migrated to an OHMS index display](https://github.com/cartograforce/TIM-Wiki-images/blob/6d89683a52271f13bd2661380d6faab9dd21fdb6/TIM-fields-migrated-to-OHMS.png?raw=true)\
_Fields for an index marked down in TIM and migrated to an OHMS index display._

![Fields for an index marked down in TIM and migrated to an Aviary index display](https://github.com/cartograforce/TIM-Wiki-images/blob/377a38e53e1d9b39308d0aa1b6ef3c981f53f311/TIM-fields-migrated-to-Aviary.png?raw=true)\
_Fields for an index marked down in TIM and migrated to an Aviary index display._

## The Preview Area

The **Preview** area in TIM was designed to allow indexers working with markdown to **proof their collection of entries** before exporting out of TIM. Changes made to fields in the **Preview** area automatically display with the appropriate markdown when the operator returns to **Notes** view. This means that "**Preview**" can be used as a WYSIWYG mode, editing fields that are delineated visually. Segment Break Timecodes must be established in **Notes**/markdown, but their associated **Title, Synopsis, Keyword** and **Notes** fields are available for editing or composition from scratch in **Preview**. 

![Preview view in the TIM Editor provides a WYSIWYG view and editor for the four fields available for each index point, associated with segment break timecodes established by markdown in the notes area](https://github.com/cartograforce/TIM-Wiki-images/blob/be4e8d9e3000b40956a0bd24cb967e6db94b5483/TIM-the-Preview-area.png?raw=true)\
_Preview view in the TIM Editor provides a WYSIWYG view and editor for the four fields available for each index point, associated with segment break timecodes established by markdown in the notes area._

## Exporting to OHMS or Aviary via OHMS.xml, CSV, or VTT

TIM editor notes that are marked down can be exported by following these steps:

1. Prepare marked-down text in TIM editor notes (enter **Preview** mode to review all fields that have been populated).
2. Press on the **export icon** located at the top right corner of the page (see Figure below).
3. Click on the “**Choose Format**” dropdown menu and select the desired format.
4. Click on the blue “**Export**” button to download to your local computer.

![Export menu panel in TIM](https://github.com/cartograforce/TIM-Wiki-images/blob/338e31580870d6212dddaf8f7b9099909cde0438/TIM-export-menu.png?raw=true)\
_Export menu panel in TIM._

## Uploading OHMS.xml or CSV into "OHMS in Aviary"

See Aviary's User Guide for instructions using the new generation of OHMS (post-2023): [OHMS in Aviary Documentation](https://coda.aviaryplatform.com/ohms-in-aviary-documentation-115)

A TIM project exported as XML or CSV format can be uploaded to OHMS by following these steps:

1. Log into your **Aviary** account
2. Select **OHMS Studio** (**OHMS Records** will display at the top left)
3. In the top right corner click **Add OHMS Record** and select **Import XML or CSV**
4. In the dialogue, hit "**Browse and upload XML or CSV files**" 
6. Navigate to the desired file, select **Open** and then **Yes**
7. Look for the uploaded file in the list of **OHMS Records**


## Uploading OHMS.xml or WebVTT into Aviary

Aviary provides a platform to manage collections of audio/video files and present timecode-linked multimedia indexes using the same data used in OHMS-based interfaces, but displayed slightly differently. An OHMS.xml or VTT file assembled in TIM can be brought into Aviary through the **Index** area/tab associated with Aviary Resources. To import into Aviary, the user needs to have an Aviary account (trial or paid account). **An Aviary “Resource" and associated media file must already be established in Aviary to upload an index.**

Aviary Resources have "**Description**" landing pages with optional metadata fields, including resource duration, publisher, agent, date, description, keywords. (See Figure below.)

To add an index in Aviary:
1. Click the **Index** tab located on the right-hand panel next to the **Description** tab. 
2. Next to the **Indexes** dropdown menu, click on the vertical ellipsis icon to view a menu of index actions. 
3. Select **Upload another index**.
4. An **Index Upload** dialogue will appear that allows you to browse your local computer to select OHMS.xml or WebVTT files.
5. Users must provide a title for the index. **Titles cannot be changed unless the index is re-imported.** OPTIONAL: Type a description of the index. This text will appear at the top of the index in a small, bold font. **This text also cannot be changed unless the index is re-imported.**
6. Once these fields have been populated click the blue **Upload Index** button to complete the process of importing.

![A typical Aviary resource with the loaded media file, resource title, and resource description](https://github.com/cartograforce/TIM-Wiki-images/blob/2136353fc9c2d56a732832c2de0addb3e5964184/TIM-typical-Aviary-view.png?raw=true)\
_A typical Aviary **Resource** with the loaded media file, resource title, and resource description._

![The dropdown menu in the Aviary resource index tab](https://github.com/cartograforce/TIM-Wiki-images/blob/e66c00dd0e21de9b468475891b69819c2ba0c054/TIM-Aviary-dropdown.png?raw=true)\
_The dropdown menu under the **Index** tab provides index action options such as upload, create, delete, etc._

![form allows index files to be uploaded to an Aviary resource](https://github.com/cartograforce/TIM-Wiki-images/blob/1eaed53f8db36ca7766ee0c941a057563d2b89e3/TIM-Aviary-upload-form.png?raw=true)\
_This form is for entering a title for the index (required) and providing an optional description before uploading to an Aviary resource._