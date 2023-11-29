To check availability of GPU: <br>
`nvidia-smi`

To run the script: <br>
`bash run.sh`

To run the script on a particular GPU:<br>

GPU 0: `CUDA_VISIBLE_DEVICES=0 bash run.sh` <br>
GPU 1: `CUDA_VISIBLE_DEVICES=1 bash run.sh` <br>
GPU 0 and GPU 1 (ensure ngpu=2): `CUDA_VISIBLE_DEVICES=0,1 bash run.sh` <br>

You run the script stage by stage too by setting the stage parameter in _**tts.sh**_.

If you get Out of Memory error, reduce (by half) _batch_bins_ in training config file.