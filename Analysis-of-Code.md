The main loop which processes the SETI@Home Work Unit starts on line 507 of the following file:
* https://github.com/FpgaAtHome/seti_fpga/blob/master/seti_boinc/client/analyzeFuncs.cpp#L507

The first thing this loop does is run "ChirpData" on the input set of Complex Data Points (Line 529)

Then it calculates an FFT of a length which is specified in the "ChirpFftPairs" struct on the Chirped Data.

After it runs a "GetPowerSpectrum" on the resulting data.

ChirpData
// What does ChirpData do?
// FPGA candidate?
FindSpikes
FindAutoCorrelation

retval = ChirpData(
                         DataIn,
                         ChirpedData,
                         chirprateind,
                         chirprate,
                         NumDataPoints,
                         swi.subband_sample_rate
                     );
					 
					 

for (ifft = 0; ifft < NumFfts; ifft++) {

	CurrentSub = fftlen * ifft;
	fftwf_execute_dft(analysis_plans[FftNum], &ChirpedData[CurrentSub], WorkData);

GetPowerSpectrum( WorkData,
                              &PowerSpectrum[CurrentSub],
                              fftlen
                            );
							
	if (state.PoT_freq_bin == -1) {
                //JWS: Don't look for Spikes at too short FFT lengths. 
                if (fftlen >= PoTInfo.SpikeMin) {
                  state.FLOP_counter+=(double)fftlen;
                  retval = FindSpikes(
                               &PowerSpectrum[CurrentSub],
                               fftlen,
                               ifft,
                               swi
                           );
                  if (retval) SETIERROR(retval,"from FindSpikes");
                }

                if (fftlen==ac_fft_len) {
                  retval = FindAutoCorrelation(
                               AutoCorrelation,
                               fftlen,
                               ifft,
                               swi
                           );
                  if (retval) SETIERROR(retval,"from FindAutoCorrelation");
                  progress += 2.0*SpikeProgressUnits(fftlen)*ProgressUnitSize/NumFfts;
                } else {
                  progress += SpikeProgressUnits(fftlen)*ProgressUnitSize/NumFfts;
                }
            }						
		retval = analyze_pot(tPowerSpectrum, NumDataPoints, ChirpFftPairs[icfft]);		