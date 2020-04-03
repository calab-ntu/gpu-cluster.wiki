| Node | Log |
|:---|:---|
| eureka00 | [2020/04/03] IB card is missing. `lspci -v \| grep Mellanox` shows nothing. |
| eureka16 | [2020/04/01] Shuts down unexpectedly. |
| eureka25 | [2020/04/02] Shuts down unexpectedly. |
| eureka33 | [2020/03/26] One Titan X GPU is missing. `/software/cuda/10.2/NVIDIA_CUDA-10.2_Samples/1_Utilities/deviceQuery/deviceQuery` shows `Detected 1 CUDA Capable device(s)` but `nvidia-smi -q` reports `Attached GPUs : 2`. <br> [2020/03/27] Marked offline |