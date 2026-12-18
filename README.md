This experiment explores how EEG signals change when a person opens or closes the eyes. 
The dataset contains 14 channels, 14,980 samples, and one eye-state label. 
We first describe the signal layout and the changes of the label during the recording. 
Then we detect outlier samples with a median absolute deviation (MAD) rule and correct them by interpolation. 
After that, we study continuous eye-state stages and the signal changes around state transitions. 
The main result is a clear frontal patter. Around eye closing, the mean frontal change becomes positive. 
While around eye opening, it becomes negative. 
These findings support a simple tool idea called EEG Transition Explorer, which can help students and early EEG users inspect multichannel changes around labeled events.

**Keywords**:

EEG, exploratory data analysis, eye state, outlier detection, topographic map
