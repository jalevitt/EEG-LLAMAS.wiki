THE LLAMAS UI

There are three main components to the LLAMAS interface: the main window, the settings window, and the streaming display figure.

THE MAIN WINDOW 

![mainwindow](https://user-images.githubusercontent.com/62147731/216673770-a1ad60d8-a654-4aa3-81a5-c432cd033094.jpg)


The main window is the first component that opens when you run EEG_LLAMAS from the command line. it is where you can begin and end new recordings, and set some basic settings regarding your recording. It has a number of sub-components

1. The LLAMAS Logo

2. The 'Begin recording' button. Pressing this will begin a new EEG recording with whatever settings you have chosen

3. The 'Save Recording' button. This opens a save dialog for the most recent recording.

4. The 'Set Path' recording. This allows you to set what folder the raw data and log file will be written into. By default, the raw data and a log file are written into .txt file in the 'Recordings' subfolder of the EEG_LLAMAS directory. This button allows you to change folder they are written into.

5. 'Open Settings' button. This button opens the second component of the UI, the settings window, which has a number of more detailed preferences for your recording. You should generally set these before each new session. Note that if you do not specify in the settings dialog, your data will not be displayed during a recording by default, although data will still be collected, and a streaming display figure will still be created (although it will remain blank).  

6. 'Number of channels' field. Allows you to specify how many channels you are using. Note that if this does not match the actual number of channels received via LSL, it will likely cause an error.

7. 'Native Sample Rate' field. Allows you to specify the native sampling rate (prior to downsampling) of your equipment.

8. 'Slow Stim Threshold' field. This field serves as a general purpose input to neurofeedback functions. We created it for use with slow wave stimulation experiments, but changing it will have no impact on core LLAMAS functionality.

9. 'Primary Channel' field. Allows you to select a channel to be targeted by neurofeedback, if desired. also can function as a second general purpose input to neurofeedback functions. changing it's value it will have no impact on core LLAMAS functionality, although the channel indicated here will always be displayed while streaming data if you use the 'UpdateMainWindow' option in the settings dialog. 

10. 'Target Sample Rate' field. Set the sample rate to which you would like to downsample. 

11. Various toggles:
* 'Use old data': if this is checked, LLAMAS will not collect new data, instead you will be prompted to select an old recording to replay
* 'Use Triggers': if this is selected, LLAMAS will expect one extra channel of data streamed from LSL to serve as the triggers. it is assumed that this will be the last channel (last row in the LSL chunk)
* 'Use Downsampling': if checked, LLAMAS will downsample from the native sample rate to the target sample rate. An anti-aliasing FIR filter will be applied prior to downsampling.
* 'Use GAC': If this is selected LLAMAS will perform Average Artifact Subtraction Gradient Artifact Correction, with parameters read from the settings window. Note that this is always done prior to downsampling.
* 'Re-reference to channels' If checked, LLAMAS will re-reference data to the channels indicated in the 'ReReferenceChannels.csv' file

12. The stop button. Pressing this will end the current recording, and prompt you to save. You can also end recording by closing the streaming display figure. 

13. 

