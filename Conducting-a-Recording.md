CONDUCTING A RECORDING WITH LLAMAS

***

This page with give you directions for how to set up and complete a recording with LLAMAS. 

1. SETTING UP EQUIPMENT

LLAMAS does not have any ability to check EEG impedances, so you should use Recorder (for BrainVision equipment) to check impedances before you begin. If you are recording in the MR scanner, we recommend checking impedances before each new recording for safety reasons. 

The Kalman filter built in to LLAMAS is dependent on the use of an EEG reference layer. For instructions on how to build one and use one please see [1,](https://www.biorxiv.org/content/10.1101/2022.11.21.515651v2) [2, ](https://doi.org/10.1016/j.jneumeth.2014.06.021) and [3, especially the supplement.](https://doi.org/10.1126/science.aax5440)

Before you begin your recording, you need to make sure that all your equipment is properly configured and that data is streaming into an LSL stream. Assuming you are using BrainVision/BrainProducts equipment, we recommend the [BrainAmp LSL app](https://github.com/brain-products/LSL-BrainAmpSeries) to get your data into LSL, although other solutions exist. To test that this is stream is available in MATLAB, you will need the [MATLAB LSL bindings](https://github.com/labstreaminglayer/liblsl-Matlab), and you can search for a stream by entering into your MATLAB command line:

`lib = lsl_loadlib(); result = lsl_resolve_byprop(lib,'type','EEG');` 

If the variable 'result' is non-empty, then there is an LSL stream for LLAMAS to open. If it is empty, then you need to troubleshoot why your LSL stream is not available.


