TIM is browser-based and can be run from any compatible web browser. Assuming a user has stable internet connection, convenient and reliable access to the web-based TIM app can be found here: <https://cartograforce.github.io/tim/>. TIM can also be run offline, though still via a local browser without an internet connection (or when a local installation is desired for other reasons). See [Advanced Topics](https://github.com/cartograforce/tim/wiki/Advanced-Topics) for local installation instructions. 

Figure 1 is a workflow diagram for TIM that expands on the [Conceptual Diagram](https://github.com/cartograforce/tim/wiki/Overview) for TIM presented above, indicating some additional details about creating and managing TIM projects.

![](
https://user-images.githubusercontent.com/44659242/231949774-d25a35cf-1d37-4b4a-8f9e-155a39313739.png)
_Figure 1. Workflow diagram for TIM_

## Starting in TIM

To work in TIM, choose an option from the “Create” menu: - **New Project** - Provides a fresh Workspace.

- **Sample Project** - Provides an example indexing project with markdown applied to the text and shown for five fields, readable in OHMS.xml. No media are loaded by default for the sample project.

- **Import** (project) - For loading previously saved “Project JSON” files from a local drive.

- “Choose a file format” 

  - When importing a Project JSON file, you must explicitly select “**JSON**” at the very bottom of the drop-down menu.
  - Other document types in this menu are rarely used. They may be removed in the next version of TIM.

![](https://lh4.googleusercontent.com/bC8rHRgPIXWF5PBmxmwU-7ljsP4NI0Kw5DCOUgj1QR_x-wShvoY3AjJEJIRfrBd9L-TTiEBxbZN6OneW4HpQXylWzkBvLSkdqjHSoKHnb2sICobhQEC8Lfg4MPSYckpmJrln_dK4ltwpFLRGx6IgBaU)
_Figure 2: The Create menu allows users to start a new project or continue a previously created JSON-saved project._

## Load video

To load an A/V file to work with in TIM, users can upload a local media file or provide a video URL. You can load any media file that has playback support in your browser.

Load local media file: 

1. Click the **media file** button
2. Navigate to and select the file you wish to load
3. A video player will appear in the upper left part of the TIM workspace with the selected video loaded

Load video via URL

1. Enter a valid video URL into the text box provided under “_or load URL_”
2. Press the **Load** button 
3. A video player will appear in the TIM workspace with the video loaded

	* *YouTube, Vimeo, Soundcloud and various other media streaming platform page URLs can be pasted into the **URL** field as-is, others may require a direct link to the media file itself to load.*
	* *If the media file loads properly a green check mark icon will appear at the end of the URL. If TIM is not able to load a media file from the URL, a red warning icon will appear instead.*

![](https://lh5.googleusercontent.com/U54VNeuUkLo4GoYqt9BSIINN4_ZTFNaQ365qg6oDlJSXr8D-qxYaj7aqyZ7dcNikPFQJ0fj-sJzLZtxZfJItq00CNigDyy409W0ACKTKodnUq99bRncYp2RMKEwn4ZSYuZQ9ijVrIQWoQXwav_iwad0)
_Figure 3: Options for loading media in TIM._

## Saving your work in TIM

TIM is a web-based application for modern browsers, i.e., it functions entirely "client-side" with no database required, meaning **there is no available file storage**. Files auto-saved in TIM are kept within the local computer in the browser’s local, short-term storage. Users need to actively manage TIM files individually by exporting and importing “Project JSON” files. Active TIM projects can be saved in JSON format, which retains the location of the active media file, of any transcript active in the transcript area, and of the contents of the notes field of the TIM Editor and its markdown code. Projects can be saved and exported as JSON by clicking the save icon button on the top right corner of the page, or selected as an option under the “Export” icon next to it. (Note: if transcript or media files associated with a particular Project JSON file get moved on your local computer between uses, they will need to be located and reloaded when the project is reopened. Naming your media, .vtt files, and the Project JSON file with some uniform components, like the last name of an interviewee, is helpful in keeping things together and easier to find if they are in different places.)

![](https://lh6.googleusercontent.com/aZZOONk_mteW6gKbiACh_OQLiCbODSn8pacIK-PftdTQQYlxW2jEvosRkmbA_Dd-H2XmsEpRPuPKvUqs1GKPQU8fs7oxvDHvR9JWnAoZbI3fvh64iqHpJEebkdSthEP8kBP1iB7z3Is1sd_cz65rM5A)
_Figure 4: Location of the “Save” button, to save as “Project JSON”_

For creating OHMS/Aviary indexes, marked-down text in TIM needs to be saved as “XML (OHMS)” files (see “Building an OHMS or Aviary index” below). Data can also be formulated as closed captioning or subtitle formats (.vtt files) or in generic formats (.txt and .csv) for a variety of uses. 
