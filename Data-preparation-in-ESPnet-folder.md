In the current working directory

`mkdir data`

`mkdir data/train`

In _data/train_, using the below scripts in each section, create the following 4 files (Kaldi style): **text, wav.scp, utt2spk, spk2utt**

**text** (example of character-based text shown):

train_gujaratimale_02799 ગામા રે રેડિયેશન વડે તેમણે ટીન પેકડ ફુડને સ્ટરીલાઈઝ કર્યા.

train_gujaratimale_02800 એ વગેરે વગેરે ઋષિઓએ, જ્યારે માર્કંડેયને ત્યાં પધાર્યા, ત્યારે માર્કંડેયે તો એમના ચરણકમળમાં શીશ ઝુકાવી દીધું.

**wav.scp**:

train_gujaratimale_02799 <full_path to train_gujaratimale_02799.wav>

train_gujaratimale_02800 <full_path_to train_gujaratimale_02800.wav>

Ex:
train_hindimale_00001 /tts/utkarsh/tts_database_22050Hz/Hindi/mono/male/train_hindimale_00001.wav

`cut -d " " -f1 text | awk '{print $1 " /tts/utkarsh/tts_database_22050Hz/Gujarati/mono/male/" $1 ".wav"}' >wav.scp`


**utt2spk**:

train_gujaratimale_02799 gujaratimale

train_gujaratimale_02800 gujaratimale


`cat text | cut -d “ “ -f1 | sed ‘s/$/ gujaratimale/g’ >utt2spk`

**spk2utt**:

`cd working_directory (espnet base directory)`

`utils/utt2spk_to_spk2utt.pl data/train/utt2spk >data/train/spk2utt`

spk2utt will look like:

gujaratimale train_gujaratimale_02799 train_gujaratimale_02800 ...

Check if data is in correct format:

`utils/validate_data_dir.sh --no-feats data/train`

Remove faulty file names from all 4 files in data/train folder
