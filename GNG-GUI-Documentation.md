Go-nogo (GNG) graphical interface documentation
This GUI allows the user to customize stimuli and delays as well as check on a mouse's progress in real-time during a Go-NoGo task. 
Control interface:
![image](https://user-images.githubusercontent.com/59070425/234401654-a142c8c9-965e-4269-9d6c-605f372430ba.png)

Top panel:
1.	Presentation #, HIT, MISS, CR, FA. - These values are updated in-real time to inform the user of the mouse’s progress. 
a.	Presentation #: displays the trial type (Go or NoGo) that the animal is currently viewing/listening
b.	HIT: correct response to Go Trial: mouse licked spout 
c.	MISS: incorrect response to Go Trial: mouse refrained from licking the spout 
d.	CR: correct response to NoGo Trial: mouse refrained from licking spout 
e.	FA: incorrect response to Go Trial: mouse licked spout 
2.	Animal ID: this can be a directory path to a saved data folder:
a.	Example: Z:\User\GNG\mouse1
3.	Dir: this allows the user to select the directory path to a saved data folder, and is used to prefill Animal ID (Item 2)
4.	Notes bar: type in notes during the experiment
5.	Write Note: click to save timestamp for note, printed at the end of the experiment


Left Panel: General Controls
1.	Experiment Duration(s): User inputs the length of the behavioral session in seconds.
a.	Example: A 5-minute session is 600s, so ‘600’ would be typed.
2.	Max Window of No Responses(s): The GUI stops the behavioral session if the mouse does not respond engage with the apparatus (i.e., does not perform a lick). User inputs the length of time corresponding to a maximum window of no responses before terminating the session. 
3.	Wait After Lick(s): User inputs how much time (in seconds) the mouse has to collect water reward. 
ITI (Intertrial Interval): the time (in seconds) in between trials. To have variable ITI lengths, the user can input two different values into the min and max. ITI and Short ITI can have the same values.  
4.	ITI min max(s): the ITI length (in seconds) which occurs after the mouse correctly responds to a GO trial (licks,“HIT”), incorrectly responds to a GO trial (withholds lick, “MISS”), or incorrectly responds to a NoGO trial (licks, “FA”).
5.	Short ITI min max(s): the ITI length (in seconds) which occurs after the mouse correctly responds to a NoGO trial (withholds licks,“CR”). 
6.	Stim Start Delay(s): the time (in seconds) before the stimulus begins. To have variable delay periods before the stimulus appears, the user must input three values: a minimum (first box), a maximum (second box), and the number of “steps” (third box). The number of steps defined will define an equal distribution between min and max. Min and max values can be decimals. Min and max values will always be included if step is greater than 1. Step must equal 1 or higher, but if a decimal value is given, value will be rounded down. See some examples for how to set this up below under “Delay Period(s)”.
7.	Delay Period(s): the time (in seconds) between the end of the stimulus and the beginning of the response window. To have variable delay periods before the stimulus appears, the user must input three values: a minimum (first box), a maximum (second box), and the number of ‘steps’ (third box). The number of steps defined will define an equal distribution between min and max. Min and max values can be decimals. Min and max values will always be included if step is greater than 1. Step must equal 1 or higher, but if a decimal value is given, value will be rounded down.
a.	Example: Single, consistent delay period. min 0.2, max 0.2, step 0.5. MISTAKE: GUI will not function as step is not an integer
b.	Example: Single, consistent delay period. min 0.2, max 0.2, step 1. Delay period is always 0.2s      
c.	Example: Single, consistent delay period. min 0.2, max 0.2, step 1.5. MISTAKE: GUI will round 1.5 to 1. Delay period is always 0.2s   
d.	Example: Single, consistent delay period. min 1, max 1, step 1. Delay period is always 1s.
e.	Example: Variable delay period. min 0, max 2, step 1. MISTAKE: GUI will not give variable delays. Delay period is always 2s.
f.	Example: Variable delay period. min 0, max 2, step 2. Delay period can be either 0s or 2s.
g.	Example: Variable delay period. min 0, max 2, step 3. Delay period can be either 0s, 1s, 2s. 
h.	Example: Variable delay period. min 0, max 2, step 4. Delay period can be either 0, 0.667s, 1.333s, 2s.
8.	Response Window(s): the time (in seconds) the mouse has to respond to the presented stimulus (i.e. lick or withhold licking).
9.	Number of Licks / sec: the number of licks per second required to be counted as a correct response.
10.	Percentage of Go Trials: determines what proportion of the trials will be GO.    
11.	Percentage of Catch Trials: determines the proportion of CATCH trials during the session. Catch Trials refer to the trials which do not display any stimulus. 
12.	CR Rule On: Trial types are selected randomly, but an underlying rule is that a trial type will not repeat more than three times consecutively. 
a.	Example: Go - Go - Go - NoGo - Go - Go -Go - NoGo.
b.	Example: NoGo - NoGo - NoGo - Go - NoGo - Go.
c.	Example:Go - NoGo - NoGo - Go. 
Selecting CR Rule On is critical for the extreme values (0% and 100%) of Percentage of Go Trials (Item 10). Selecting this allows for 0% Go trials to actually give 0 Go trials or 100% Go trials to actually give only Go trials. The CR Rule states that after a correct NoGo Trial (which results in a correct reject) a Go Trial will be given, aka forces a Go Trial. In other words, selecting CR Rule ON allows for a correct NoGo trial to be immediately followed by a Go Trial. 
13.	Trial Start Signal: This is a drop down menu that allows the user to choose the stimulus (auditory/visual) to indicate that the trial has started. If none is chosen, then duration and volume are voided even if there are values in those boxes.
14.	Duration(s): duration of the trial start signal.
15.	Volume: If an auditory start signal is chosen, then the user can also specify.
16.	Start Tone Pitch (kHz):  If an auditory start signal is chosen, then the user can also specify.
17.	Free Reward: This automatically dispenses a water reward during the presentation of a GO stimulus. 
18.	Early Lick Reset: This restarts the ITI timer whenever the mouse licks outside of (so either before or after) the Response Window (Item 8). ITI timer continues to restart until mouse refrains from licking the spout.  
19.	Punishment Signal: This is a drop down menu that allows the user to choose the stimulus (auditory/visual) to indicate that the wrong choice was made for a NoGo Trial (or a “FA”). This requires that Percentage of Go Trials (Item 10) be less than 100 (so to have a few NoGo trials). Otherwise, even if the option besides ‘None’ is selected for the Punishment Signal and Items 20-23 have values, there will be no punishment. 
20.	Punishment Volume: If an auditory start signal is chosen, then the user can also specify. 
21.	Punishment Timeout: In addition to the ITI, this window time is not reward if lick occurs. 
22.	Duration (s): This is the duration of the auditory or visual punishment which occurs concurrently with the punishment timeout. 
23.	Punishment Tone (kHz): If an auditory start signal is chosen, then the user can also specify.
Center panels: Go Stimulus/ NO- Go Stimulus
(This applies also to the NO-Go Stimulus panel as well)
The Go Stimulus and NO -Go Stimulus can be either both visual or both auditory or mixed. 
1.	Visual: must be selected to be displayed. Values in Items 2 - 6 are voided if Visual is not selected. 
2.	Speed (line delay, ms): preset
3.	Stimulation freq (Stimulation frequency) (Hz): User specifies an integer value for the number of presentations of the stimulus per second. 
4.	Stimulus duration (ms): User specifies an integer value the duration of stimulus presentation.
5.	Vis Stim Type (Visual Stimulus Type): This is a drop-down menu that allows the user to choose the visual stimulus type: full panel, vertical stripes, horizontal stripes, left diagonal, right diagonal, single vertical stripe, single horizontal stripe. 
6.	Stripe/Bar Thickness: This is a drop-down menu that allows the user to choose the stimulus thickness of the bars. 
a.	Suggested: Stripe bar 1-2 is suggested for single and multiple vertical/horizontal bars. 
7.	Auditory: must be selected to be displayed. Values in Items 8 - 11 are voided if Auditory is not selected. 
8.	Volume: If an auditory start signal is chosen, then the user can also specify
9.	Stimulation freq (Stimulation frequency) (Hz): User specifies an integer value for the number of presentations of the stimulus per second. 
10.	Stimulus duration (ms): User specifies an integer value the duration of stimulus presentation.
11.	Auditory Stim Type (Visual Stimulus Type): This is a drop down menu that allows the user to choose the auditory stimulus type: tone, white noise. 
12.	Stimulus side: Which side the stimulus is presented on. Go and NO -GO Stimulus can be both presented on the same side if both Left options are chosen or both Right options are chosen in the respective Go and NO-Go panels

Right panel
Buttons:
1.	Brightness: User specifies an integer value for the brightness of the visual stimulus, whether as Go signal, NO-GO signal, Trial Start Signal, or Punishment signal. 

Spout Control
1.	Linear/Servo: spout movement system
2.	Disable Center Spout: disabling the movement of the Center Spout as Center spout moves after Delay Period (Left Panel:General Controls Item 7). When this is chosen, Full Rct/Rest/Full Out (Item 3-5) will not function. 
a.	Suggested: Make sure that Spout is in Full Out (Item 5) position before enabling Disable Center Spout. This is useful during the beginning stages of Go/NOGo training so mice associate reward to stimulus rather than movement of the spout. 
The user has the option of using one spout (“Spout C”), two spouts (“Spouts LR”) or three spouts (“Spout C” + “Spouts LR”). The following applies to both Spout C and SpoutsLR
3.	Full Rct (Full retract): this places the spout at its furthest position from the mouse. Make sure Disable Center Spout (Item 2) is not chosen to check this, but after confirming this position, you can re-enable Disable Center Spout. (Item 2).
4.	Rest: this should be the position that spout remains in through Delay Period (Left Panel:General Controls Item 7). Mouse should not be able to lick spout when spout is at rest. Make sure Disable Center Spout (Item 2) is not chosen to check this, but after confirming this position, you can re-enable Disable Center Spout. (Item 2).
5.	Full Out: this should be the position that spout remains in until after Delay Period (Left Panel: General Controls Item 7). Mouse should be able to lick spout when spout is at Full Out but not at Rest. Make sure Disable Center Spout (Item 2) is not chosen to check this, but after confirming this position, you can re-enable Disable Center Spout. (Item 2).

Bottom panels:
Buttons:
1.	Do a Lick: GUI command interpreted as a lick from the animal
a.	Suggested use: trouble shooting. User can make a response (a “Lick”) to check GUI set-up.
2.	Start/Stop: This button appears as “Start” to initiate the trial but displays “Stop” during the trial. Clicking this button when it is labeled “Stop” will stop the trial.  
3.	Save Settings: All GUI variables can be saved into a Matlab Data file. This file can be saved into a data folder specified by the user (similar to Animal ID, Top panel Item 4) and used in conjunction with Load Settings (Item 5). 
4.	Load Settings: All GUI variables can be loaded from a Matlab Data file saved in a folder specified by the user if Save Settings was used (Item 3). 
Tone Test
If an auditory stimulus was chosen for the following (whether for Trial Start Signal [Left Panel:General Controls Item 13], Punishment Signal [Left Panel:General Controls Item 19], or  Go/No-GO stimulus [Center panels: Go Stimulus/ NO- Go Stimulus Item 7]), the following allows the user to check the auditory stimulus.
1.	L ON: this allows the user to check the L side speaker.
2.	Vol + (under L ON): user can change the volume for L ON check 
3.	R ON: this allows the user to check the R side speaker.
4.	Vol + (under R ON): user can change the volume for R ON check 

Light test
If an visual stimulus was chosen for the following (whether for Trial Start Signal [Left Panel:General Controls Item 13], Punishment Signal [Left Panel:General Controls Item 19], or  Go/No-GO stimulus [Center panels: Go Stimulus/ NO- Go Stimulus Item 7]), the following allows the user to check the visual stimulus. The following also assumes that the user has a 3 LED panel system to display the visual stimulus. 
1.	Flash L: this allows the user to check the Left (L) side LED panel.
2.	Flash C: this allows the user to check the Center (C) side LED panel.
3.	Flash R: this allows the user to check the Right (R) side LED panel.
4.	Light Sequence: this allows the user to run all the LED panels going from L to C to R.

Valve Control
During the GO/NoGO task, reward is dispensed via Free Reward (Left Panel:General Controls, Item 17) or during the trial when a “HIT” (the correct response [licking] to the Go trials) occurs.
1.	Reward: the user can dispense a reward manually.
a.	Suggested uses:	
i.	Setting up the behavioral rig to make sure the reward system is working before starting the session.
ii.	Setting up the spout height and distance from the mouse’s tongue.
iii.	Motivating mouse during the session  
2.	Open Valve “time (ms)”: Depending on the spout system, this value indicates how long the solenoid valve will remain open to dispense water. 
a.	Suggested: User should use a pipette to measure the amount of water dispensed per ms open.    

Detailed state machine for the go-nogo task (GNG)
![image](https://user-images.githubusercontent.com/59070425/234401744-8a0406ae-7ddf-4f90-ab07-8a09c0925b01.png)
