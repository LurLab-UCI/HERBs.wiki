This GUI allows the user to customize stimuli and presentation intervals for sensory stimuli. 
Control interface:
![image](https://user-images.githubusercontent.com/59070425/234401941-b7307e4b-4007-4b25-99cb-0607ed8e492a.png)

Main push buttons: 
•	Start: Starts program with input settings
•	Presentation #: will update for each stimulus presentation
•	Save Settings: will save current settings as .txt for future input
•	Load Settings: will allow you to select a pre-saved settings file from previous session

Stimulus Test:
•	Tone test: plays a continuous tone with the frequency (tone pitch) as is selected in auditory stimulus settings (refer F) 
Note: volume adjustments for tone test should be made with these buttons instead of manual input in auditory stimulus settings (F)
•	Light test: 
i.	Flash L/C/R: flashes a subpart of selected panel; this function can be used to test that panels are responsive
ii.	All LED pattern: full panel will light up 
iii.	Light Sequence: displays bars in each panel sequentially starting with the left panel

Experiment Type: Select stimulus type
•	Visual only: Refer to E
•	Auditory Only: Refer to F
•	Visual + auditory: option to present both visual and auditory stimuli, refer to settings for both E and F, note below if delay between stimulus types desired
i.	visual first: note that if there is a delay and this tick box is not selected, will automatically play auditory stimulus first.
ii.	Delay between: in milliseconds; if set to 0, will present visual and auditory stimuli simultaneously

Experiment settings:
•	Stimulus side: Select either left/right/center (center for visual center panel)
i.	Alternating: Recommended to use even numbers so that both sides are presented the same number of times. 
Note: If using the Combination type visual stimulus, it is recommended to use in multiples of four, where each page in a set of four is one presentation.
ii.	Simultaneous (for visual only): Will present the stimuli on both the left and right side
Note: visual, moving bars stimulus type selected, orientations will be top  bottom, bottom  top, inner  outer, outer  inner
•	Stimulus timers:
i.	Interval min/max: time in seconds for inter-trial intervals between presentations 
ii.	Number of presentations: number of times stimulus to be presented
Note: if presenting visual stimulus, that this number should be set in such a way that the experimenter desires based on visual stimulus type 

Visual Stimulus Settings
•	Brightness: brightness level of LED panels, recommended value 1-2
•	Speed (line delay, ms): for moving lines if stimulus type single bars/double bars selected
•	Stimulation frequency (Hz): presentation per second; “blinking” effect depending on stimulus duration
•	Stimulus duration (ms): total stimulus presentation time in milliseconds
•	Stimulus Type
i.	Small panel: outer edge most 4x9 of panel
ii.	Full panel: entire panel
iii.	Horizontal stripes: horizontal stripe pattern across entire panel
iv.	Vertical stripes: vertical stripe pattern across entire panel
v.	Single bars: single-line moving bar in all four directions
 (ie., L R, RL, Top  bottom, or bottom  top   in random order)
Note: one set of all four directions will count as one presentation
vi.	Double bars: moving double-bar in all four directions
vii.	Combination: set of pages displaying vertical, horizontal, 45°, -45° bars of a selected bar thickness (only for combination) in random order
Note: The pages are NOT moving, and each orientation counts as one presentation. Therefore, it is recommended to input number of presentations in multiples of four so that each orientation is presented an equal number of times.
•	Stripe Thickness: select 1–3-line thickness for combination type
	
Auditory Stimulus Settings
•	Volume: up to 63. Calibration recommended.
•	Tone Pitch (kHz): 2-32 kHz
•	Stimulation frequency (Hz): number of beeps per second
•	Stimulus duration (ms): for stimulus frequency
i.e., frequency 5Hz, duration 1000ms will play 5 beeps (100 ms each) per second in one presentation	
•	Stimulus type:
i.	Tone: pure tone based on selected tone pitch (kHz)
ii.	White noise: combination of waveforms that produce white noise
