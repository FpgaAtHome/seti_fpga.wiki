
Analysis of seti_analze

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