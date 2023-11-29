In _run.sh_, make the following modifications:

_--token_type char_

You can modify token_type to ["char", "bpe", "word", "phn"]. “bpe” requires bpemodel. 

**(Note: For phone-based text, the token_type should still be “char”, unless you use any grapheme to phoneme rules inside the code for text processing)**

_--cleaner tacotron to --cleaner None_ (as cleaner customised to ljspeech data)

For Fastspeech2, ensure that 

_train_config=conf/tuning/train_fastspeech2.yaml_

_inference_config=conf/tuning/decode_fastspeech.yaml_
