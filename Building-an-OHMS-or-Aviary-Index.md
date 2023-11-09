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

![Markdown for four fields for a single timecode in Notes area](https://user-images.githubusercontent.com/44659242/231952602-a2396e3f-de98-4a97-a941-92c9c7432a44.png)
_Markdown for four fields for a single timecode point of an index in the TIM Editor Notes area._

The Figures below show how the fields marked down in TIM appear in OHMS and Aviary:

![Fields for an index marked down in TIM and migrated to an OHMS index display](https://user-images.githubusercontent.com/44659242/231952192-ebca5326-3fe1-493b-a2bb-0dc542eb9b86.png)
_Fields for an index marked down in TIM and migrated to an OHMS index display._

![Fields for an index marked down in TIM and migrated to an Aviary index display](https://user-images.githubusercontent.com/44659242/231952294-8ded37f3-0364-455a-9249-5b843da37ac3.png)
_Fields for an index marked down in TIM and migrated to an Aviary index display._

## The Preview Area

The **Preview** area in TIM was designed to allow indexers working with markdown in the **Notes** area to **proof their collection of entries** before exporting out of TIM (as an OHMS.xml or .csv file). Because changes made to fields in the **Preview** area automatically display with the appropriate markdown when returning to **Notes** view, the "Preview" area can also be used as a WYSIWYG editor, i.e., with editable fields delineated visually. Segment Break Timecodes must be established in **Notes**/markdown. After that, their associated **Title, Synopsis, Keyword** and **Notes** fields are available in **Preview** for indexers to freely edit content that has already been composed, or to fill these fields from scratch. 

![Preview view in the TIM Editor provides a WYSIWYG view and editor for the four fields available for each index point, associated with segment break timecodes established by markdown in the notes area](https://user-images.githubusercontent.com/44659242/231961514-74c4403b-c1e0-4b58-a040-4f25b18e23ba.png)
_Preview view in the TIM Editor provides a WYSIWYG view and editor for the four fields available for each index point, associated with segment break timecodes established by markdown in the notes area._

## Exporting to OHMS or Aviary via OHMS.xml

Text constructed with [markdown](#markdown-for-ohmsxml-fields) for an index in TIM editor notes can be exported as OHMS.xml by following these steps:
1. Prepare marked-down text in TIM editor notes (click the “**Preview**” button to check the populated fields of the index).
2. Press on the **export icon** located at the top right corner of the page.
3. Click on the “**Choose Format**” dropdown menu and select **XML (OHMS)**
4. To download the OHMS.xml file to your local computer, click on the blue “**Export**” button

![Export menu panel in TIM](https://user-images.githubusercontent.com/44659242/235052220-6a0e094f-b90d-430d-9aa8-6dd93d6a4755.png)
_Export menu panel in TIM._

## Uploading OHMS.xml into "OHMS in Aviary"

See the manual for the new generation of OHMS in the Aviary User Guide: [OHMS in Aviary Documentation](https://coda.aviaryplatform.com/ohms-in-aviary-documentation-115)

A TIM project that has been [exported to OHMS or Aviary](#exporting-to-ohms-or-aviary-via-ohmsxml) in XML format can be uploaded to OHMS by following these steps:

1. Log into your Aviary account
2. Select "OHMS Studio" (OHMS Records will display)
3. In the top right corner select "Add OHMS Record"
4. Select "Import XML or CSV"
5. Press the **Save** button

The figure below highlights steps 2, 3, and 5 on OHMS Import page

![Import Interviews page in OHMS that allows OHMS users to import XML-indexed files](https://user-images.githubusercontent.com/44659242/235052418-7b8b2ca8-7be5-4ea8-99c1-fb02dde08bb8.png)
_Import Interviews page in OHMS that allows OHMS users to import XML-indexed files._

Your imported XML-indexed project file will appear under the **INTERVIEWS** tab in your OHMS repository

## Uploading OHMS.xml into Aviary

An OHMS.xml can be brought directly into Aviary from a file assembled, arranged, and exported from TIM. It is an option to bring the file into OHMS first for minor edits or to check the look of the index in that environment.

1. To import an OHMS index into Aviary, the indexer needs to have an Aviary paid account (trial periods are available) and the media file being indexed must be imported into Aviary before and independently of the index. 
2. Once the audio/video–called a “Resource” in Aviary–is in Aviary, an index from TIM can be added to the media. 
3. For the “Resource” created, you must enter a project name. This will be the name that is now associated with this specific “Resource”. In addition, there are “Resource” description metadata fields (duration, publisher, agent, date, description, keywords) that are recommended to be filled out (view figure 1 of this section).
4. The OHMS.xml can now be uploaded to this “Resource” by clicking the **Index** tab located on the right-hand panel. Within the Index content section, click on the vertical ellipsis icon to view a dropdown menu of index actions. Select the “Upload another index” option.
5. An **Index Upload** panel will appear that allows you to browse your local computer to select the OHMS.xml, provide a title for the index selected and type a description about the index. Once these fields have been populated click the blue Upload Index button to complete the process of importing the OHMS.xml file.

![A typical Aviary resource with the loaded media file, project name, and resource description](https://user-images.githubusercontent.com/44659242/235052619-b0cb22f3-1f83-4a1d-8486-7eee2b6e6857.png)
_A typical Aviary resource with the loaded media file, project name, and resource description._

![The dropdown menu in the Aviary resource index tab](https://user-images.githubusercontent.com/44659242/235052726-ed863ac7-0527-4ffc-a204-c2d9bdffb794.png)
_The dropdown menu in the Aviary resource index tab provides index action options such as upload, create, delete, and so on._

![form allows index files to be uploaded to an Aviary resource](https://user-images.githubusercontent.com/44659242/235052790-4feed780-2de1-4ffb-b126-cb237a76e68a.png)
_This form allows index files to be uploaded to an Aviary resource by selecting the file on the local device, entering a title for the index, and providing a small description._