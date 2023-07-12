LOOK AT README GOOGLE DOC FOR NEWER FRONT MATTER RE: QUICKSTART - CAN'T ACCESS GOOGLE DOC AT THE MOMENT


# Timecode Indexing Module (TIM) Quick Start Instructions

## About TIM and A/V media transcription and indexing 

**TIM** is an open-source browser-based app for **creating, editing, and annotating text indexes for A/V media files.** Timecode indexes can be added simply by typing keyboard shortcut commands and descriptive text/keywords/synopses in the editing window at any point in the media file. 

**TIM** is an elegant and flexible tool for creating and enhancing text transcripts using plain text or Markdown formatting. It is especially useful for generating transcripts and associated metadata for the [Aviary](https://www.aviaryplatform.com) and [OHMS](https://www.oralhistoryonline.org) oral history hosting platforms where interactive, synchronized, and searchable transcripts for media files are desired. 

**TIM** can be used to generate timecode-linked transcripts from scratch or can incorporate existing transcripts which can then be built upon to include rich metadata for archival/preservation/cataloging purposes. 

## Using the hosted web app (*no installation or account/login required*):

1. Go to **[https://cartograforce.github.io/tim/](https://cartograforce.github.io/tim/)** to load the web app in your browser window.

2. In the **Create** menu, click the **New project** button to begin a new TIM indexing project, or click the **Import** button to upload a saved TIM project file in JSON format.

![Web app home page](https://user-images.githubusercontent.com/44659242/231949872-f8871c0a-4ebb-4221-95aa-991e5a53fcec.png)

3. In an empty TIM project, click the *Choose* **media file** button to load an audio or video file from your local computer *OR* under *or load URL*, paste the direct URL of a media file hosted on the web and click the **Load** button. You can load any media file that has playback support in your browser. 

	* *YouTube, Vimeo, Soundcloud and various other media streaming platform page URLs can be pasted into the **URL** field as-is, others may require a direct link to the media file itself to load.*
	* *If the media file loads properly a green check mark icon will appear at the end of the URL. If TIM is not able to load a media file from the URL, a red warning icon will appear instead.*

![Blank project - load media](https://user-images.githubusercontent.com/44659242/231949945-bcfdae5c-3890-4eb7-a796-90dc4053f814.png)

4. Using the playback controls in the floating media player window or the controls in the main toolbar at the top of the TIM project window, you can play/pause, skip forward or back, and control playback speed. You may also use the ESC key on yor keyboard to play/pause the media file. 

![TIM workspace](https://user-images.githubusercontent.com/44659242/231950347-f57d99a4-2bc1-48bb-a657-a6bcb141cd29.png)

5. When media is playing or paused, type **CTRL-j** (PC) or **CMD-j** (MacOS) to mark a timecode point in the default Notes mode.

	* The resulting timecode in [HH:MM:SS] format will appear in the editing window and a corresponding dot will appear in the Timeline in the toolbar.
	* A standalone timecode marker with no accompanying text represents a Segment heading. 
	* Typing some a text "note" after a timecode marker changes a bold segment heading timecode into an inline marker in a smaller type size and highlighted in blue. In its simplest form, the text after the marker can be a transcript or tags/keywords for indexing the content of the media. 
	* Clicking on any timecode marker in the text editing area will jump to the corresponding time in the media file loaded into the viewer window. 
	* Text in the text editing area can be formatted with Markdown. 

| Keyboard Command  | TIM Function | Notes |
| ------------- | ------------- | ----------- |
|**ESC**| Play/Pause media file |               |
|**CMD/CTRL + j**| Insert single timecode marker | Timecode marker appears at current media playback location |
|**CMD/CTRL + SHIFT + j**| Insert multiple timecode markers | Inserts 4 timecode markers at one second intervals; interval between markers adjustable in Settings |
|**CTRL + [**|Skip media file backward|Skip backward one second; interval adjustable in Settings. CTRL key for both Mac/Windows|
|**CTRL + ]**|Skip media file forward|Skip forward one second; interval adjustable in Settings. CTRL key for both Mac/Windows|

6. Clicking on the Preview button at the top of the text editing window switches from Notes mode to Preview mode where Segment titles, Synopsis, Keywords, and Notes fields can be edited. These fields are required if OMHS compatible indexing metadata export is desired. These fields can also be completed by typing Markdown-formatted text in the Notes mode.

7. To save your TIM project, click the "floppy disk" Save icon at the top right of the project window. This will save your work as a JSON file on your local computer which can then be loaded and edited again later. 

8. **WebVTT section/transcript import section goes here**
\
