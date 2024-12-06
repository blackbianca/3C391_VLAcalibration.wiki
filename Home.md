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

`##########################################`
`##### Begin Task: flagdata           #####`
`.`
`.`
`.`
`.`
`Backup original flags before applying new flags`
`Table type is Measurement Set`
`Creating new backup flag file called flagdata_1`
`Table type is Measurement Set`
`Manual mode is active`
`Initializing the agents`
`autocorr is 0`
`There are 1 valid agents in list`
`Running the agentflagger tool`
`------------------------------------------------------------------------------------ `
`Chunk = 1 [progress: 100%], Observation = 0, Array = 0, Scan = 1, Field = 0 (J1331+3030), Spw = 0, Channels = 64, Corrs = [ RR RL LR LL ], Total Rows = 650`
`=> Data flagged so far 100%`
`==================================================================================== `
`=> Percentage of data flagged in table selection: 100%`
`=> Writing flags to the MS`
`.`
`.`
`##### End Task: flagdata             #####`
`##########################################`


