
| Argument       | Description                              |
| -------------- | ---------------------------------------- |
| --list-devices | print list of available devices and exit |
| -cmoe, --cpu-moe | keep all Mixture of Experts (MoE) weights in the CPU (env: LLAMA_ARG_CPU_MOE) |
| -ncmoe, --n-cpu-moe N | keep the Mixture of Experts (MoE) weights of the first N layers in the CPU (env: LLAMA_ARG_N_CPU_MOE) |
| -ngl, --gpu-layers, --n-gpu-layers N | max. number of layers to store in VRAM, either an exact number, 'auto', or 'all' (default: auto) (env: LLAMA_ARG_N_GPU_LAYERS) |
| -hf, -hfr, --hf-repo <user>/<model>[:quant] | Hugging Face model repository; quant is optional, case-insensitive, default to Q4_K_M, or falls back to the first file in the repo if Q4_K_M doesn't exist. mmproj is also downloaded automatically if available. to disable, add --no-mmproj; example: ggml-org/GLM-4.7-Flash-GGUF:Q4_K_M (default: unused) (env: LLAMA_ARG_HF_REPO) |
| --log-disable | Log disable |
| -ctk, --cache-type-k TYPE | KV cache data type for K : f32, f16, bf16, q8_0, q4_0, q4_1, iq4_nl, q5_0, q5_1 (default: f16) (env: LLAMA_ARG_CACHE_TYPE_K) |
| -ctv, --cache-type-v TYPE | KV cache data type for V : f32, f16, bf16, q8_0, q4_0, q4_1, iq4_nl, q5_0, q5_1 (default: f16) (env: LLAMA_ARG_CACHE_TYPE_V) |
