This GUI allows the user to customize stimuli, delays and task strategy, as well as check on a mouse's progress in real-time during a 2AFC task. 
Control interface:

![image](https://user-images.githubusercontent.com/59070425/234401229-d9ba8dcb-1d4f-4081-9318-af5fce09146e.png)

Top panel:
1.	Start: starts running the behavior
2.	Trial #: number of trials completed 
3.	State: progress in the state machine (useful for troubleshooting) 
4.	L Trials: total number of left trials completed 
5.	R Trials: total number of right trials completed 
6.	L Correct: number of correct left trials
7.	R Correct: number of correct right trials
8.	LRetr/InCorr: number of retrials / incorrect trials on the left 
9.	RRetr/InCorr: number of retrials / incorrect trials on the right 
10.	Animal ID: this can be a directory path to a saved data folder:
a.	Example: Z:\User\GNG\mouse1
11.	Dir: this allows the user to select the directory path to a saved data folder, and is used to prefill Animal ID (Item 2)
12.	Notes bar: type in notes during the experiment
13.	Write Note: click to save timestamp for note, printed at the end of the experiment

Left Panel: General Controls
1.	Experiment Duration(s): User inputs the length of the behavioral session in seconds.
a.	Example: A 5-minute session is 600s, so ‘600’ would be typed.
2.	State1 Timeout (s): The GUI stops the behavioral session if the mouse does not respond (ie, does not perform a lick) on the center spout to initiate the next trial. 
3.	State3 Timeout (s): The GUI stops the behavioral session if the mouse does not respond (ie, does not perform a lick) on one of the side spouts to make a decision. 
4.	ITI min max(s): the Inter Trial Interval length (in seconds), randomly selected in the given range
5.	Number of Licks Required: the number of licks required to be counted as a correct response.
6.	Lick Time Requirement: the amount of time (s) the lick requirement needs to be completed
7.	Wait before state 2 and 4: time allowed for the mouse to collect the reward before spout moves out of the way.    
8.	Timeout punishment: check box if animal is to be punished for exceeding state time (given in #2 and 3).    
9.	Wrong lick punishment: check box if animal is to get punishment for incorrect choice.
10.	Air Puff (ms): if air puff is given as punishment set the opening time for air valve (0 if no air puff punishment)
11.	Punishment Tone time (s): Length of punishment sound.
12.	Punishment Rest time (s): Length of punishment timeout (including tone time).
13.	Punishment volume: Volume of punishment sound.
14.	Retrial mode: Check if animal is allowed to try again with the same stimulus after an incorrect choice.
15.	Percent retrial rewards: Defines what proportion of retrials are rewarded.
16.	Free Reward: This dispenses a water reward during the stim presentation. 
17.	Forced sequence: Check this box if defined (not random) sequence of left and right trials is requested, number of left and right trials are defined in the boxes below. Check boxes determine if left or right trials start the sequence. Useful for bias correction. Sequences can be further refined by uploading a sequence file on the right side of the GUI in “Input File” section.
18.	Bias Correction Active: Check the box for automated bias correction. This looks at a given number of trials (set below) and if a given proportion of them are biased it automatically offers the opposite side. Number of tested trials and required difference are defined in the boxes below.

Center-Left panel: Timer and Delay Controls 
1.	Stable delays: Check if delays throughout the experiment are meant to be unchanging. 
a.	Stim Start Delay (s): sets the delay between advancing the center spout into reach and the start of the stimulus
b.	Time Center Spout Available: Sets how long the center spout remains in reach before refracting and switching over to the side spouts. 
2.	Variable Stim Start Delay: Check for the delay between center spout available and stimulus presentation is to be variable. Delays are set in the Delay Table below
a.	Time Center Spout Available: Sets how long the center spout remains in reach before refracting and switching over to the side spouts. 
3.	Variable Time Center Spout Available: Check for the delay between stimulus presentation and center spout retraction is to be variable. Delays are set in the Delay Table below
a.	Stim Start Delay (s): sets the delay between advancing the center spout into reach and the start of the stimulus
4.	Delay Table: sets the durations for variable delays. Range is defined as min and max, in seconds, steps are defined as number of steps.
5.	First lick no reward: Suppresses reward on the first lick to Center spout. 
6.	TCSA reward: check if want to give a reward for continued licking during the Time Center Spout Available duration.
7.	Override Consec Constraints: overrides logic for maximum number of trials on the same side in a row. 
8.	TCSA Lick Time Window: defines the time window for receiving TCSA reward
9.	Percentage Training Trials: Defines the proportion of training (easy, simple choice) trials during the experiment. Typically 60-70% of all trials should be “training trials” to maintain motivation. 
10.	Percentage of Right rewards: Defines how are the left and right trials split, moving away from 50% could aid bias correction, 66% or above for one side requires Override Consec Constraints to be checked. 
11.	Percentage of Center rewards: Defines what proportion of trial initiations on central port are rewarded. 

Center-Right panel: stimulus controls
1.	Tone Pitch (kHz): defines the pitch of the stimulus in kHz if sound is used
2.	Light / Tone / Noise: radio buttons select the type of stimulus 
3.	Brightness: defines the brightness of the LED panels if visual stimulus is used
4.	Volume: defines the volume of the auditory stimulus if sound is used
5.	Side discrimination: select if the task is based on discriminating between left and right stimulus location
a.	2 Panel Light: only the two side panels are used
b.	Full Panel Trng: if checked, the whole panel lights up, option for training
c.	6 Panel Light: randomly shows stimuli in one of 6 locations on the LED crescent for psychometric testing, works well with visual stim, would require additional speakers for auditory (auditory not tested)
d.	No Test Punish: when checked, suppresses punishment on light location that are not the training locations
e.	Stim_duration (s): length of the stimulus
f.	Stim_cycle_duration (s): duration of a single stim cycle, allows precise control between stim on and off times
g.	Number of stim cycles: defines how many stim cycles are ran. If a lick is detected, stimulus stops.
6.	Rate Discrimination: select if the task is based on discriminating between stimulus rates, mutually exclusive with Side discrimination
a.	Higher Rate Crct: when checked, the higher of the presented rates signals lick Right
b.	2 Rates Only: only present two rates
c.	Single panel: when checked, only one panel / speaker presents stimulus, default is left side for a right hemisphere recording
d.	Mixed rates: select for psychometric testing of rate discrimination, rates are calculated on a log scale between the High Rate (Hz) and Low Rate (Hz) defined below, actual rates are displayed in the Active Rates window to the right of the settings.
e.	No Test Punish: when checked, suppresses punishment on light location that are not the training locations
f.	High Rate (Hz): defines the high boundary of stimulus rates
g.	Low Rate (Hz):  defines the low boundary of stimulus rates
h.	Duration: defines how long is the stimulus presented

Right panel
1.	Input file: Allow the upload of a predetermined sequence of left and right trails as detailed above. 
2.	Light Control: buttons test the light panels
a.	Flash L: this allows the user to check the Left (L) side LED panel.
b.	Flash C: this allows the user to check the Center (C) side LED panel.
c.	Flash R: this allows the user to check the Right (R) side LED panel.
d.	Light Sequence: this allows the user to run all the LED panels going (L, C, R).
3.	Tone Control: buttons test the speakers
a.	L ON: this allows the user to check the L side speaker.
b.	Vol + (under L ON): user can change the volume for L ON check 
c.	R ON: this allows the user to check the R side speaker.
d.	Vol + (under R ON): user can change the volume for R ON check 
4.	Valve Control: buttons test the reward solenoids
a.	Reward buttons: dispense one reward from respective spout
b.	Open Valve: continuously open respective valve (eg. to fill or empty lines)
c.	Reward_pulses (ms): sets solenoid valve opening times for each spout

Center-bottom panel
1.	Save Settings: save all GUI parameters to file
2.	Load Settings: load previously saved GUI parameters from file
3.	Buttons L, C, R: mimic a lick to respective spout (for debugging)
4.	Send Air Puff: send an air puff of duration defined in General Controls
5.	Servo controls
a.	Linear/Servo: chose spout movement system
b.	Spout1 Rest: determines extension of center spout at rest
c.	Spout1 Ext: determines extension of center spout at full extension
d.	Spout2 Rest: determines extension of side spouts at rest
e.	Spout2 Ext: determines extension of side spouts at full extension
f.	Full out: sends all spouts to full extension (as determined above)
g.	FullRetract: sends all spouts to fully retracted position
h.	ToRest: sends all spouts to rest position
i.	C Out: only sends central spout out
j.	LR Out: only sends side spouts out

Detailed state machine for the two-alternative forced choice task (2AFC):
![image](https://user-images.githubusercontent.com/59070425/234401335-7d93b68d-f6f8-4853-8e3e-06d0726ccd29.png)
