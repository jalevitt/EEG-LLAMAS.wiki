CONDUCTING A RECORDING WITH LLAMAS

***

This page with give you directions for how to set up and complete a recording with LLAMAS. 

1. SETTING UP EQUIPMENT

LLAMAS does not have any ability to check EEG impedances, so you should use Recorder (for BrainVision equipment) to check impedances before you begin. If you are recording in the MR scanner, we recommend checking impedances before each new recording for safety reasons. The equipment cannot be connected to both Recorder and the LSL app at the same time, so you will need to switch between them.

The Kalman filter built in to LLAMAS for BCG artifact removal is dependent on the use of an EEG reference layer. For instructions on how to build one and use one please see [1,](https://www.biorxiv.org/content/10.1101/2022.11.21.515651v2) [2, ](https://doi.org/10.1016/j.jneumeth.2014.06.021) and [3, especially the supplement.](https://doi.org/10.1126/science.aax5440). If you do not plan to use the Kalman filter, then you don't need a reference layer.

Before you begin your recording, you need to make sure that all your equipment is properly configured and that data is streaming into an LSL stream. Assuming you are using BrainVision/BrainProducts equipment, we recommend the [BrainAmp LSL app](https://github.com/brain-products/LSL-BrainAmpSeries) to get your data into LSL, although other solutions exist. To test that this is stream is available in MATLAB, you will need the [MATLAB LSL bindings](https://github.com/labstreaminglayer/liblsl-Matlab), and you can search for a stream by entering into your MATLAB command line:

`>> lib = lsl_loadlib(); result = lsl_resolve_byprop(lib,'type','EEG');` 

If the variable 'result' is non-empty, then there is an LSL stream for LLAMAS to open. If it is empty, then you need to troubleshoot why your LSL stream is not available.

2. SETTING UP LLAMAS

To open a new LLAMAS window, enter `>> EEG_LLAMAS` into your MATLAB command line. Before you begin a new recording, you should double check all your settings. Please see the [Interface](https://github.com/jalevitt/EEG-LLAMAS/wiki/Interface) page of the wiki for info on how to choose settings. It is very likely that you will want the updateMainWindow option selected to plot the data in real time, and Kalman_chunk to remove BCG artifacts if you are in the MR scanner. 

You should also make sure that you have navigated to your EEG_LLAMAS folder within MATLAB, or else you should use the 'Set Path' button to choose a new default path.

3. STARTING A RECORDING

Once you have set up equipment, checked impedances, created an LSL stream, and confirmed your settings, you can begin a new recording. To do this, press 'Begin Recording.' You will see several lines of text output in your MATLAB command window. If MATLAB hangs after printing 'Resolving an EEG stream...' then it is likely that you need to double check the availability of your LSL stream.