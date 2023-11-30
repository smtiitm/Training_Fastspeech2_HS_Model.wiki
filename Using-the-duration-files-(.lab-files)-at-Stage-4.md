# Pointing to Durations Generated from Hybrid Segmentation or MFA

**Duration file**: Every phone is assigned a fixed number of frames, including any space or special characters in the text. <br>
<br>

In text_HS, make sure the text start with “$” and end with “.” Remove all spaces between words. 

Example: _train_hindimale_00025 $usE,jaqgalIjAnwaroqsEडarlagtAथA._

Use the script after getting phone text:

```bash
mv text_HS_without_space temp
cat temp | cut -d “ “ -f1 >col1
cat temp | cut -d “ “ -f2- >col2
sed -i ‘s/^,/\$/g’ col2
sed -i ‘s/,$/\./g’ col2
sed -i ‘s/ //g’ col2
paste -d’ ‘ col1 col2 >text_HS_without_space
rm col1 col2 temp
```


After completing Stage 4, execute the following commands to assign duration info for train, dev and eval set:

```bash
# Create a folder for duration information
mkdir duration_info

# Copy the duration file to the duration_info folder
cp duration_file_HS duration_info/

# Navigate to the duration_info folder
cd duration_info

# Create subfolders for training, development, and evaluation
mkdir tr_no_dev dev eval1

# Process training data
cat ../dump/raw/tr_no_dev/text | cut -d " " -f1 > tr_no_dev/copy.sh
sed -i 's/^/grep \"/g' tr_no_dev/copy.sh
sed -i 's/$/\" ..\/duration_file_HS >> durations/g' tr_no_dev/copy.sh
sed -i '1i #!/bin/bash' tr_no_dev/copy.sh
cd tr_no_dev
bash copy.sh
rm copy.sh
cd ../

# Process development data
cat ../dump/raw/dev/text | cut -d " " -f1 > dev/copy.sh
sed -i 's/^/grep \"/g' dev/copy.sh
sed -i 's/$/\" ..\/duration_file_HS >> durations/g' dev/copy.sh
sed -i '1i #!/bin/bash' dev/copy.sh
cd dev
bash copy.sh
rm copy.sh
cd ../

# Process evaluation data
cat ../dump/raw/eval1/text | cut -d " " -f1 > eval1/copy.sh
sed -i 's/^/grep \"/g' eval1/copy.sh
sed -i 's/$/\" ..\/duration_file_HS >> durations/g' eval1/copy.sh
sed -i '1i #!/bin/bash' eval1/copy.sh
cd eval1
bash copy.sh
rm copy.sh
cd ../
