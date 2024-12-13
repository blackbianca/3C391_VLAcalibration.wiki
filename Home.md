Welcome to the 3C391_VLAcalibration wiki!
My idea here is to learn about the basics of calibration following the CASA tutorial available at https://casaguides.nrao.edu/index.php/VLA_Continuum_Tutorial_3C391-CASA6.4.1.

**About the source** 3C391 is a SN remnant, first obseved in 1969 by Caswell. It reveals a nonthermal spectrum, an extended brightness distribution and evidence of a shell structure. It also has an X-rays counterpart and traces of a cold gas cloud around it.

### Outline of the procedure
The observations actually contain several scans.
* **J1331+3030** = 3C 286 will be used as a **calibrator for amplitudes** and for bandpass calibration. This is scan 0.
* **J1822-0938** will serve as **phase calibrator**. This is scan 1.
* **J0319+4130** = 3C 84 will serve as **polarization calibrator**. This is scan 9.
* 3C391 C1--C7 contain 7 fields surrounding the SNR. These are scan 2-8.

# Getting info about observations
We start by getting basic info on the observation. We will run the `listobs` task to get observation time, frequency setup, source list, antenna locations. Find the output attached here below. Note that the first scans are dedicated to the calibrators. Also note that for this example we are going to work with a single spectral window. One antenna will need to be flagged because it doesn't have the C-and receiver.

[3C391_listobs.txt](https://github.com/user-attachments/files/18015230/3C391_listobs.txt)

We can run the task `plotants` to plot the antenna configuration.
![3C391_antenna_config](https://github.com/user-attachments/assets/14d8658c-dad2-4211-b4a1-f9c0ef1dff54)

Note that for calibration we want to select antennas close to the center of the array.


# Flagging
Flagging starts from ruling out the data already reported as bad, if already reported. We set up the `flagdata` task
* `flagbackup=True` saves a copy of the existing set of flags before entering any new flag
* `mode='manual'` means that specific data are selected to be edited
* `scan='1'` means we only select the first scan
Running flagdata will display the outcome in the CASAlogger. Flags that existed for this dataset before running this are save into a file (_flagdata_1_). Say that from the observer's log we know antenna ea13 does not have a C-band receiver  and antenna ea15 had corrupted data. We therefore run `flagdata` again, but this time including `antenna='ea13,ea15'`. Keep in mind that antenna ea13 and antenna 13 are not the same antenna.

It is known that the array need some time to settle down at the beginning of the scan, so we want to get rid of the initial samples from the start of each scan. This is known as quacking. We set `mode='quack'`, `quackinterval=10.0`, which means that we set the sampling time to 10 seconds and `quackmode='beg'`.

Both manual and quack mode come from prior knowledge on flagging. Now we want to have a proper look at the data to see if something went wrong during this specific dataset. We run plotms to have a direct look at the visibilities. We only plot the left- and right-handed polarization correlation products. Cross-correlated terms will be zero, since we are observing non-polarized sources. Since we are only interested in correlation vs time, we average over all antennas, making plotting faster.

![amp_phase](https://github.com/user-attachments/assets/e8900a9c-5d29-4e1f-b46a-c8d0d85971aa)


***
The `plotms` task shows the visibilities from the observation. The last source observed, meaning the polarization calibrator **J0319+4130**, is shown in purple, and is the brightest one. The black visibilities belong instead to **J1331+3030**, the amplitude calibrator, which was observed both at the beginnning and a third way through the observation. Magenta identifies the complex gain calibrator **J1822-0938**. The other colors all identify the target, but with the 7 different pointings used. Calibration will reduce the scatter.
***

some way to display the data:

![amp_vs_uvdist](https://github.com/user-attachments/assets/9252e1da-6ac0-4691-b627-cfd0eecad12d)

This one is for field 0, which is for the bandpass calibrator calibrator. Apart from the scatter, one can appreciate that amplitude distribution is pretty constant as a function of UV distance, which is baseline length. This means that the source we're observing is pointlike, since the FT of a point source, i.e. a delta function, is a constant function.

![amp_vs_uvdist_target](https://github.com/user-attachments/assets/b37da985-985a-4a30-87e4-0ee725f53fb8)

If we set the field to 8 (one of the pointings for the target) and produce the same plot we see visibilities decreasing with baseline legnth, indicating a highly resolved source. The baseline length where the visibility function reaches 1/2 of peak height can be an estimate for the angular size of the source, keeping in mind that angular scale[rad]$\propto$1/baselin in $\lambda$

![phase_vs_freq_calibrator](https://github.com/user-attachments/assets/fb0fda14-9c9e-4ec8-b412-2985442ed8f2)

Going back to the bandpass calibrator, we can display the phase vs frequency trend for a single baseline, which is linear. This means that there are delays to be calibrated for.

![vis_vs_time_antenna](https://github.com/user-attachments/assets/e852a860-1f11-451a-abc6-3b0afc1d30a2)

Finally, we can display all visibilities f ro a single antenna vs time, and see that flagging antennas ea13 and ea15 had some effect, as the visibilites there are missing. There are some missing chunks even with antennas 1, 6 and 13 (ea02, ea08, ea16). Antenna 3 (ea049 is missing the last scan, antenna 23 (ea26) is missing several towards the end. None of these should be chosen as reference antenna during calibration (see below).

# Calibration
The process of calibration can be further subdivided into pre-calibration steps and calibration itself. All the following steps will act on the calibrators, in order to get an estimate of the correction factors that will later be applied to target observation visibilities. Formally, this can be written in matrix form as

$V^{obs}_{ij}(u,v,f)=b_{ij}[B_i(f,t)B^T_j(f,t)]g_i(t)g_j(y)V^{true}_{ij}(u,v,f)e^{i[\theta_i(t)-\theta_j(t)]}$

where:
* $i,j$ are the indexes for two antennas
* $g_i$ and $\theta_i$ represent amplitude and phase solutions. Together, they make a complex number called **antenna gain**, and determines the antenna response. Gain depends on time as it varies with atmospheric conditions, temperature and other factors
* $B_i$ is the complex bandpass solution, that codifies the instrumental response as a function of frequency, but it can vary with time as well
* b(t) is the baseline term

Now we are going to run tasks that will save solutions to table files, that we'll be able to use later with the target.

### Antenna Positions
First we need to correct for the antenna position by running `gencal`. NRAO monitor antenna positions periodically. Knowing baselines is fundamental to compute uv distances and they're basically incorporated in the $b_{ij}$ term. When running `gencal`, we specify `caltype='antpos'`.

### Initial Flux Density Scaling
Next step is to provide a flux density value for the amplitude calibrator J1331+3030. The amplitude-flux scale was set long ago by observations of 3C295, and then transferred to a small set of other sources which became primary flux density calibrators, including ours. The correct scale is contained into the `setjy` task, so w just need to run it. Specifying `listmodels=True` will print all available calibrator models. We can choose any model we like and also choose the scale we like the most among the available ones. We set `standard='Perley-Butler 2017'`. We also set `scalebychan=True` to ahve the flux scale vary with channles as well, to mantain the information about the spectral index of the calibrator. Note that we did not calibrated amplitudes yet, we have just saved the scale.

### Initial Phase Calibration
We need to do a quick round of phase calibration before going into bandpass calibration. The reason for that is to average over the small variations of phase with time in the bandpass, which may have a huge impact on bandpass calibration. Scans happening at different elevations may present different gain variations. We run `gaincal` with `calmode='p'` to solve for phase versus time for the central channels on all three calibrators. This saves the gain solutions to a table. If we use `plotms` again, we can iterate through the solutions antenna by antenna. The only antenna displaying a weird output is antenna ea05, which phase is oscillating between two states. We add ea05 to flagged antennas, using `flagdata` again. It's also important to specify a spectral window which is good enough, usually we pick the central 10% of the channels, in our case `spw='0:27-36'`, hopefully not affected by RFI.

We can now run gaincal again, but this time selecting the bandpass calibrator only, using the field entry. This is to save into a table the gain solutions for the bandpass calibrator, which we're gonna use later.

### Delay Calibration
Last thing to do before bandpass calibration: solving for antenna-based time delays. We run `gaincal` with `calmode='K'`. The solutions span within about 4 nanoseconds, as expected.

## Bandpass Calibration
Now we need to tune the answer of the antenna with frequency. The dependence is shown in the following plot.

![amp_vs_channel](https://github.com/user-attachments/assets/41f503ac-5c2f-49dc-9e24-4259b4da0a42)

All observations with VLA are taken in spectral line mode, even if the science is targeted on the continuum. This mode requires bandpass solution to account for gain variations with frequency. So we can run `bandpass` on the bandpass calibrator. Since these are continuum observations, we can combine all scans per each antenna. To do so, we set _solint=inf_ and _combine=scan_, thus combining solutions at all times and scans. _Bandtype='B'_ provides a bandpass solution on a channel-by-channel basis.

After the bandpass calibration, these are the solutions for amplitude and phase:
![gainamp_vs_channel_Antennaea01@W09,ea02@E02,ea03@E09,ea04@W01](https://github.com/user-attachments/assets/74a21823-8f93-49e7-a096-4d0fade491ce)
![gainphase_vs_channel_Antennaea01@W09,ea02@E02,ea03@E09,ea04@W01](https://github.com/user-attachments/assets/1fd5ea3f-5127-4802-9f8d-05f6415fc369)


## Gain calibration
Next step is to derive $g_i$ and $\theta_i$. Amplitude g is derived by reference to a standard flux density calibrator. Keep in mind that flux calibrators are chosen to be bright and well-known. We start from the flux calibrator and run `gaincal`. We exclude the channels more at the edge of the spectral window, as they have a vey different response in terms of electronics as we can see from the amplitude vs channel plot above. We then perform the same run for the phase calibrator, thus determining the appropriate complex gains for a direction in the sky close to the target source, where the phase calibrator should also be chosen. Note that flux scale is absolute, while phase scale is not, in fact we choose an antenna to be our reference at phase zero, in our case_ea21_.

After these two runs, we can have a look at the gain solutions, which should be smooth as a function of time. For each plot there are two panels, each one referring to a polarization mode.

![plotms_3c391-G1-phase_Poln0,1](https://github.com/user-attachments/assets/2136657b-2e90-443b-8827-aa369b677f01)
![plotms_3c391-G1-amp_Poln0,1](https://github.com/user-attachments/assets/89ee3607-dc7b-4218-9867-a7c954687ae1)

Note that the lower gain solution values (about 1.0) are the ones of the flux calibrator. This means that we're not there yet in terms of scaling. We also check that the antenna chosen as a reference (_ea21_) has phase zero, as it should be by definition.

![ea21_phase](https://github.com/user-attachments/assets/a6c98e7e-7d37-46af-9c51-bba5d3d57d03)

Now, we already know the flux density for the primary/flux calibrator, but we don't know that for the secondary/phase calibrator. We only assumed a point-like model for it. We use the flux calibrator to determine the system response to a source of known flux density and assume that mean gain amplitude are the same for the secondary calibrator as well, thus finding the true flux of the secondary calibrator. To do that, we need to use the `fluxscale` task to define a scale, which will be saved into a flux table. `reference` entry will take in the primary calibrator, while `transfer` will apply the scale to the phase calibrator. 

After we run this task, we can call `plotms` on the fluxtable and see that gain amplitudes are now very close to unity.



### Applying calibration
We now have all correcting elements saved into tables, and we need to apply it to the full observation dataset. We use the `applycal` task for that. Note that visibilities are saved into the _DATA_ column in the .ms file, and running `applycal` will generate another table called _CORRECTED_DATA_. First, we run the task on the fields of the two calibrators. The gaintable entry requires a list with all calibrating factors we computed in the previous steps: antenna positions, flux scales, delay and bandpass. We also add the `gainfield` entry, that requires a list specifying which calibrator field to use, and set the `interp` entry to `nearest`.

Finally, we apply the same task to the target field. In `gainfield`, we put the secondary calibrator, which is close to the target and is also now calibrated. 

We now have fully calibrated visibilities. Using the `split` task, we generate a final dataset with the calibrated data, splitting off the 'corrected' data column for the science targets alone.


# Imaging

It's time to make an image out of the calibrated visibilities we've just saved, recalling that visibilities and sky brightness distribution are one the FT of the other.

$I(l,m)=\int V(u,v) e^{2\pi i(ul+vm)}dudv$