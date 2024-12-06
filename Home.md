Welcome to the 3C391_VLAcalibration wiki!
My idea here to learn about the basics of calibration following the CASA tutorial available at https://casaguides.nrao.edu/index.php/VLA_Continuum_Tutorial_3C391-CASA6.4.1.

# About the source
3C391 is a SN remnant, first obseved in 1969 by Caswell. It reveals a nonthermal spectrum, an extended brightness distribution and evidence of a shell structure. It also has an X-rays counterpart and traces of a cold gas cloud around it.

# Outline of the procedure
The observations actually contain several objects.
J1331+3030 = 3C 286 will be used as a calibrator for amplitudes and for bandpass calibration
J1822-0938 will serve as phase calibrator
J0319+4130 = 3C 84 will serve as polarization calibrator
3C391 C1--C7 contain 7 fields surrounding the SNR

# Observations
We start by getting basic info on the observation. We will run the listobs task to get observation time, frequency setup, source list, antenna locations. Find the output attached here below. Note that the first scans are dedicated to the calibrators. Also note that for this example we are going to work with a single spectral window. One antenna will need to be flagged because it doesn't have the C-and receiver.

[3C391_listobs.txt](https://github.com/user-attachments/files/18015230/3C391_listobs.txt)

We can run the task plotants to plot the antenna configuration.
![3C391_antenna_config](https://github.com/user-attachments/assets/14d8658c-dad2-4211-b4a1-f9c0ef1dff54)
Note that for calibration we want to select antennas close to the center of the array.


## Flagging
Flagging starts from ruling out the data already reported as bad, if already reported. We set up
* `flagbackup=True` saves a copy of the existing set of flags before entering any new flag
* `mode='manual'` means that specific data are selected to be edited
* `scan='1'` means we only select the first scan
Running flagdata displays the following

`_2024-12-06 17:19:26	INFO	flagdata::::casa	##########################################_`
`_2024-12-06 17:19:26	INFO	flagdata::::casa	##### Begin Task: flagdata           #####_`
`_2024-12-06 17:19:26	INFO	flagdata::::casa	flagdata( vis='3c391_ctm_mosaic_10s_spw0.ms', mode='manual', autocorr=False, inpfile='', reason='any', tbuff=0.0, spw='', field='', antenna='', uvrange='', timerange='', correlation='', scan='1', intent='', array='', observation='', feed='', clipminmax=[], datacolumn='DATA', clipoutside=True, channelavg=False, chanbin=1, timeavg=False, timebin='0s', clipzeros=False, quackinterval=1.0, quackmode='beg', quackincrement=False, tolerance=0.0, addantenna='', lowerlimit=0.0, upperlimit=90.0, ntime='scan', combinescans=False, timecutoff=4.0, freqcutoff=3.0, timefit='line', freqfit='poly', maxnpieces=7, flagdimension='freqtime', usewindowstats='none', halfwin=1, extendflags=True, winsize=3, timedev='', freqdev='', timedevscale=5.0, freqdevscale=5.0, spectralmax=1000000.0, spectralmin=0.0, antint_ref_antenna='', minchanfrac=0.6, verbose=False, extendpols=True, growtime=50.0, growfreq=50.0, growaround=False, flagneartime=False, flagnearfreq=False, minrel=0.0, maxrel=1.0, minabs=0, maxabs=-1, spwchan=False, spwcorr=False, basecnt=False, fieldcnt=False, name='Summary', action='apply', display='', flagbackup=True, savepars=False, cmdreason='', outfile='', overwrite=True, writeflags=True )_`
`_2024-12-06 17:19:26	INFO	flagdata::::casa	Backup original flags before applying new flags_`
`_2024-12-06 17:19:26	INFO	AgentFlagger::open	Table type is Measurement Set_`
`_2024-12-06 17:19:26	INFO	FlagVersion::saveFlagVersion	Creating new backup flag file called flagdata_3_`
`_2024-12-06 17:19:28	INFO	AgentFlagger::open	Table type is Measurement Set_`
`_2024-12-06 17:19:28	INFO	flagdata::::casa	Manual mode is active_`
`_2024-12-06 17:19:28	INFO	flagdata::::casa	Initializing the agents_`
`_2024-12-06 17:19:28	INFO	AgentFlagger::initAgents	There are initially 1 agents in the list. Agents: manual_`
`_2024-12-06 17:19:28	INFO	Manual::setAgentParameters 	autocorr is 0_`
`_2024-12-06 17:19:28	INFO	AgentFlagger::initAgents	There are 1 valid agents in the list. Agents: manual_`
`_2024-12-06 17:19:28	INFO	flagdata::::casa	Running the agentflagger tool_`
`_2024-12-06 17:19:28	INFO	FlagMSHandler::	Chunk = 1 [progress: 100%], Observation = 0, Array = 0, Scan = 1, Field = 0 (J1331+3030), Spw = 0, Channels = 64, Corrs = [ RR RL LR LL ], Total Rows = 650_`
`_2024-12-06 17:19:28	INFO	Manual::chunkSummary	=> Data flagged so far 100% (166400/166400)_`
`_2024-12-06 17:19:28	INFO	FlagMSHandler::nextChunk 	==================================================================================== _`
`_2024-12-06 17:19:28	INFO	Manual::tableSummary	=> Percentage of data flagged in table selection: 100%_`
`_2024-12-06 17:19:28	INFO	AgentFlagger::run	=> Writing flags to the MS_`
`_2024-12-06 17:19:28	INFO	flagdata::::casa	Task flagdata complete. Start time: 2024-12-06 18:19:26.228101 End time: 2024-12-06 18:19:27.751576_`
`_2024-12-06 17:19:28	INFO	flagdata::::casa	##### End Task: flagdata             #####_`
`_2024-12-06 17:19:28	INFO	flagdata::::casa	##########################################_`


