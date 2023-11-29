In _tts.sh_, make the following modifications (22050 Hz): <br>

_fs=22050_               &nbsp;&nbsp;	# Sampling rate. <br>
_n_fft=1024_             	&nbsp;&nbsp;# The number of FFT points.<br>
_n_shift=256_            	&nbsp;&nbsp;# The number of shift points.<br>
_win_length=1024_        &nbsp;&nbsp;# Window length.<br>
_fmin=0_               	&nbsp;&nbsp;# Minimum frequency of Mel basis.<br>
_fmax=8000_             &nbsp;&nbsp;	# Maximum frequency of Mel basis.<br>
_n_mels=80_		&nbsp;&nbsp;# Number of Mel bins<br>
_cleaner=None_ <br>
_token_type as required_ <br>
_min_wav_duration and max_wav_duration as required_ <br>
_write_collected_feats=true_   &nbsp;&nbsp;# Allow the statistics to be written prior to training<br>
<br>
<br>
For 48 kHz sampling rate, use the following for feature extraction (modify in both _run.sh and tts.sh_)<br>
<br>
_fs=48000_             	&nbsp;&nbsp;# Sampling rate.<br>
_n_fft=2048_             	&nbsp;&nbsp;# The number of FFT points.<br>
_n_shift=512_            	&nbsp;&nbsp;# The number of shift points.<br>
_win_length=2048_       &nbsp;&nbsp; # Window length.<br>
<br>
Note that feature extraction in the vocoder also should be matched accordingly.

