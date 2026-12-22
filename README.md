# 2AFC-SABV

### Data shared here are from:

Active Sampling and Sex Differences in Perceptual Decision Making in Rats  
Jensen Palmer, Kevin Chavez Lopez, and Mark Laubach  
Department of Neuroscience, American University, Washington, DC, USA  

Trial-by-trial behavioral data from a two-alternative forced-choice task using
variable luminance cues and mixtures of female and male rats.

### Cohort_1.csv

This file contains trial-by-trial data for all rats in cohort 1  
(9 rats, 3 sessions each, 8,850 trials; experiments conducted March-July 2024).

Columns are:

name: name of the rat  
date:  date of the experiment (YYYY-MM-DD)  
session:  session number (1-3)  
sex:  sex of the rat (M or F)  
time:  experimental time of the trial in seconds from session start  
sampling_time:  time spent sampling the cue at the center port in seconds  
chosen_port_latency:  latency to reach the chosen port in seconds (RT)  
cue:  number of active LEDs presented (1, 4, 16)  
target:  side of the cued port (L or R)  
choice:  side of the chosen port (L or R)  
reward_port_latency: time to travel to the reward port in seconds  
error:  0 = choice of the cued port, 1 = choice of the non-cued port  
iti:  inter-trial interval in seconds  

### Cohort_2.csv

This file contains trial-by-trial data for all rats in cohort 2  
(22 rats, 3 sessions each, 15,636 trials; experiments conducted August 2024-May 2025).  
Columns are the same as in Cohort_1.csv, plus:

cue_pad:  cue padding based on the previous session's minimum RT in seconds  
cue_duration:  duration of cue in seconds (sampling time + cue_pad)  
