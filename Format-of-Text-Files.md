Text file can be character-based or phone-based. Character-based representation is the raw text file in UTF-8 format. Phone-based representation requires grapheme to phoneme (G2P) rules. Phone-based representation in the E2E framework can be obtained in 2 ways:
Use character-based text and have a separate module in the training code to perform G2P
Initially it converts the text to phone-based representation and then processes it in the code similar to the character-based representation.
Recent architectures work mainly with phone-based representation.

Text file (character-based):

train_hindimale_00001 प्रसिद्द कबीर अध्येता, पुरुषोत्तम अग्रवाल का यह शोध आलेख, उस रामानंद की खोज करता है.
train_hindimale_00002 किन्तु आधुनिक पांडित्य, न सिर्फ़ एक ब्राह्मण रामानंद के, एक जुलाहे कबीर का गुरु होने से, बल्कि दोनों के समकालीन होने से भी, इनकार करता है.

Text file (phone-based):

train_hindimale_00001 prasidd kabIr aधyEtA, puruषottam agrawAl kA yah शoध AlEख, us rAmAnaqd kI खoj kartA hऐ.
train_hindimale_00002 kintu Aधunik pAqडitya, na sirf Ek brAhmaण rAmAnaqd kE, Ek julAhE kabIr kA guru honE sE, balki donoq kE samkAlIn honE sE BI, inkAr kartA hऐ.

Use **_get_phone_text_mono_** (_generate_phone_text.sh_ file)folder to convert character-based text to phone-based text for Indian languages. It is important to clean the data to remove noise in the text. Ex: (), convert numbers and abbreviations to text, replace “hyphen” with space, etc. 

For Indian English text: Use G2P rules (https://github.com/Kyubyong/g2p) and then map phones to CLS. Use get_phone_text_IE folder to convert character-based text to phone-based text for English.
There is a dictionary of  English words with Indian English pronunciations (which may need corrections for certain words). So this dictionary can be used and only for out of vocabulary words or new words, [Kyubyong](https://github.com/Kyubyong/g2p) G2P rules can be used