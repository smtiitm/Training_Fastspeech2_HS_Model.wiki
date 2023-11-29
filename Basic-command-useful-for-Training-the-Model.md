Welcome to the Train_FastSpeech2_HS.


Basic Commands:

Details about wavfile:

_**soxi <wavfile>**_

Wave files can be processed at 48 KHz or 22.05 KHz. It is important that based on the sampling rate of audio files, all the feature extraction parameters should be set accordingly in the TTS training code.

Downsampling audio files to 22050 Hz (required if training systems with audio files at 22.05 kHz)-- for all files in a directory:

****_for f in *.wav; do sox -S $f -r 22050 "<output_folder>/$f"; done_****

[optional] Trim initial and final SIL from wavfiles (parameters can be modified to suit a particular dataset):

**_for file in *.wav; do sox "$file" "<output_folder>/${file%.wav}.wav" silence 1 0.01 0.05% reverse silence 1 0.01 0.05% reverse; done_**


[optional] Normalize audio files:

**_for f in *.wav; do sox --norm $f <output_folder>/$f; done_**

Visualise wav files: wavesurfer, audacity (sudo apt-get install <package_name>)
