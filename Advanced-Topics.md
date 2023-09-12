# Settings  
The default Settings for TIM are shown in the figure below. All selections pertain to a particular browser application (e.g., Chrome, Firefox, etc.) and persist and between sessions/tabs.

[Settings screen shot]
The default setting on the Settings menu panel in TIM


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



# TIM via command line 

## Local Installation 
You can clone a copy of TIM and install and run it locally on a PC or mac using the following tools and instructions through the command line. (PC: run > cmd; Mac: via Terminal app)

Install the following prerequisite on your computer. 

* [Node Package Manager](https://www.npmjs.com/) (Run version 16 of Node.js)
* [Git](https://git-scm.com/)

In your command line terminal, navigate to a preferred directory for the local installation of the TIM repository. ($ = command line in the current directory, comments in pink)

[Command snippet: Commands for TIM installation]
# Clone the TIM repository CODE SNIPPET
<!---
# Clone the TIM repository
$ git clone https://github.com/cartograforce/tim.git 
# Go into the repository (i.e., into the new “tim” folder) 
$ cd tim 
# Install dependencies 
$ npm install--->


## Running the application

Before proceeding make sure that you have followed the installation steps above.

[Command snippet: Command to run TIM application locally]
<!---# Within the tim directory, start the application 
$ npm start--->


This will run the application locally on your computer. Visit http://localhost:3000/ to view it in the browser.

https://docs.google.com/document/d/169xxhq1oAwWXGWXv9960dMnOmUCN8EIzte-ZHk-1-wM/edit#heading=h.xns7cjh136wm

# Structure of TIM’s JSON file

The code snippet below displays the structure of the TIM Project JSON, as exported from TIM for the “Interview with Steve Zahn” project. (For reference, the same indexed interview can be seen in OHMS, [here](https://nunncenter.net/ohms-spokedb/render.php?cachefile=2013oh132_ww401_ohm.xml).)

[Code snippet: Structure of TIM Project JSON file]
