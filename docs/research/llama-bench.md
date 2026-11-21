# llama-bench

https://github.com/ggml-org/llama.cpp/blob/master/tools/llama-bench/README.md

```shell
usage: llama-bench [options]

options:
  -h, --help
  --numa <distribute|isolate|numactl>       numa mode (default: disabled)
  -r, --repetitions <n>                     number of times to repeat each test (default: 5)
  --prio <-1|0|1|2|3>                       process/thread priority (default: 0)
  --delay <0...N> (seconds)                 delay between each test (default: 0)
  -o, --output <csv|json|jsonl|md|sql>      output format printed to stdout (default: md)
  -oe, --output-err <csv|json|jsonl|md|sql> output format printed to stderr (default: none)
  --list-devices                            list available devices and exit
  -v, --verbose                             verbose output
  --progress                                print test progress indicators
  --no-warmup                               skip warmup runs before benchmarking
  -fitt, --fit-target <MiB>                 fit model to device memory with this margin per device in MiB (default: off)
  -fitc, --fit-ctx <n>                      minimum ctx size for --fit-target (default: 0)
  -rpc, --rpc <rpc_servers>                 register RPC devices (comma separated)

test parameters:
  -m, --model <filename>                    (default: models/7B/ggml-model-q4_0.gguf)
  -hf, -hfr, --hf-repo <user>/<model>[:quant] Hugging Face model repository; quant is optional, case-insensitive
                                            default to Q4_K_M, or falls back to the first file in the repo if Q4_K_M doesn't exist.
                                            example: ggml-org/GLM-4.7-Flash-GGUF:Q4_K_M
                                            (default: unused)
  -hff, --hf-file <file>                    Hugging Face model file. If specified, it will override the quant in --hf-repo
                                            (default: unused)
  -hft, --hf-token <token>                  Hugging Face access token
                                            (default: value from HF_TOKEN environment variable)
  -p, --n-prompt <n>                        (default: 512)
  -n, --n-gen <n>                           (default: 128)
  -pg <pp,tg>                               (default: )
  -d, --n-depth <n>                         (default: 0)
  -b, --batch-size <n>                      (default: 2048)
  -ub, --ubatch-size <n>                    (default: 512)
  -ctk, --cache-type-k <t>                  (default: f16)
  -ctv, --cache-type-v <t>                  (default: f16)
  -t, --threads <n>                         (default: system dependent)
  -C, --cpu-mask <hex,hex>                  (default: 0x0)
  --cpu-strict <0|1>                        (default: 0)
  --poll <0...100>                          (default: 50)
  -ngl, --n-gpu-layers <n>                  (default: -1)
  -ncmoe, --n-cpu-moe <n>                   (default: 0)
  -sm, --split-mode <none|layer|row|tensor> (default: layer)
  -mg, --main-gpu <i>                       (default: 0)
  -nkvo, --no-kv-offload <0|1>              (default: 0)
  -fa, --flash-attn <on|off|auto>           (default: auto)
  -dev, --device <dev0/dev1/...>            (default: auto)
  -lm, --load-mode <auto|none|mmap|mlock|mmap+mlock|dio>
                                            (default: auto)
  -lzm, --lazy-mode <on|auto|off>           (default: auto)
  -embd, --embeddings <0|1>                 (default: 0)
  -ts, --tensor-split <ts0/ts1/..>          (default: 0)
  -ot --override-tensor <tensor name pattern>=<buffer type>;...
                                            (default: disabled)
  -nopo, --no-op-offload <0|1>              (default: 0)
  --no-host <0|1>                           (default: 0)
  --repack <0|1>                            (default: 1)

Multiple values can be given for each parameter by separating them with ','
or by specifying the parameter multiple times. Ranges can be given as
'first-last' or 'first-last+step' or 'first-last*mult'.
```


```shell
export LLAMA_BENCH_REPEAT=3 # Nr of repeats for each configuration
export LLAMA_BENCH_PROMPT=512 # Token prefil
export LLAMA_BENCH_GEN=128 # Tokens generated
export LLAMA_BENCH_CACHE=q8_0

# llama-bench -m Qwen3.6-27B-IQ4_XS.gguf -m Qwen3.6-35B-A3B-UD-IQ4_XS.gguf -ngl 99 -ncmoe 0,28 -p 512 -n 128 -r 3 -ctk q8_0 -ctv q8_0
llama-bench -ngl 99 -ncmoe 0,28 -p $LLAMA_BENCH_PROMPT -n $LLAMA_BENCH_GEN -r $LLAMA_BENCH_REPEAT -ctk $LLAMA_BENCH_CACHE -ctv $LLAMA_BENCH_CACHE

```

-m models/unsloth/Qwen3.6-27B-MTP-GGUF/Qwen3.6-27B-UD-Q4_K_XL.gguf -m models/unsloth/Qwen3.6-35B-A3B-MTP-GGUF/Qwen3.6-35B-A3B-UD-IQ4_NL.gguf -m models/unsloth/Qwen3.6-35B-A3B-MTP-GGUF/Qwen3.6-35B-A3B-UD-Q6_K_XL.gguf

## GPD Pocket 4

`llama-bench -ngl 99 -ncmoe 0,28 -p 512 -n 128 -r 3 -ctk q8_0 -ctv q8_0`

| model                          |       size |     params | backend    | ngl |  n_cpu_moe | type_k | type_v |            test |                  t/s |
| ------------------------------ | ---------: | ---------: | ---------- | --: | ---------: | -----: | -----: | --------------: | -------------------: |
| qwen35 27B Q4_K - Medium       |  16.67 GiB |    27.32 B | ROCm       |  99 |          0 |   q8_0 |   q8_0 |           pp512 |        129.87 ± 0.20 |
| qwen35 27B Q4_K - Medium       |  16.67 GiB |    27.32 B | ROCm       |  99 |          0 |   q8_0 |   q8_0 |           tg128 |          3.71 ± 1.30 |
| qwen35 27B Q4_K - Medium       |  16.67 GiB |    27.32 B | ROCm       |  99 |         28 |   q8_0 |   q8_0 |           pp512 |       113.87 ± 10.86 |
| qwen35 27B Q4_K - Medium       |  16.67 GiB |    27.32 B | ROCm       |  99 |         28 |   q8_0 |   q8_0 |           tg128 |          2.19 ± 0.08 |
| qwen35moe 35B.A3B IQ4_NL - 4.5 bpw |  17.25 GiB |    35.51 B | ROCm       |  99 |          0 |   q8_0 |   q8_0 |           pp512 |        367.30 ± 4.09 |
| qwen35moe 35B.A3B IQ4_NL - 4.5 bpw |  17.25 GiB |    35.51 B | ROCm       |  99 |          0 |   q8_0 |   q8_0 |           tg128 |         13.47 ± 0.07 |
| qwen35moe 35B.A3B IQ4_NL - 4.5 bpw |  17.25 GiB |    35.51 B | ROCm       |  99 |         28 |   q8_0 |   q8_0 |           pp512 |        339.93 ± 1.64 |
| qwen35moe 35B.A3B IQ4_NL - 4.5 bpw |  17.25 GiB |    35.51 B | ROCm       |  99 |         28 |   q8_0 |   q8_0 |           tg128 |         11.11 ± 1.77 |
| qwen35moe 35B.A3B Q6_K         |  30.36 GiB |    35.51 B | ROCm       |  99 |          0 |   q8_0 |   q8_0 |           pp512 |       486.20 ± 33.64 |
| qwen35moe 35B.A3B Q6_K         |  30.36 GiB |    35.51 B | ROCm       |  99 |          0 |   q8_0 |   q8_0 |           tg128 |         13.02 ± 0.07 |

--no-kv-offload <0|1>
--load-mode mlock --fit-target 1536 --flash-attn off --batch-size 2048 --ubatch-size 512
`llama-bench -ngl 99 -ncmoe 0,28 -p 512 -n 128 -r 3 -ctk q8_0 -ctv q8_0 --load-mode mlock --fit-target 1536 --flash-attn on --batch-size 2048 --ubatch-size 512`

```
llama-bench -ngl 99 -ncmoe 0,28 -p 512 -n 128 -r 3 -ctk q8_0 -ctv q8_0 --load-mode mlock --fit-target 1536 --flash-attn on --batch-size 2048 --ubatch-size 512 -m models/unsloth/Qwen3.6-35B-A3B-MTP-GGUF/Qwen3.6-35B-A3B-UD-IQ4_NL.gguf
ggml_cuda_init: found 1 ROCm devices (Total VRAM: 49152 MiB):
  Device 0: AMD Radeon 890M Graphics, gfx1150 (0x1150), VMM: no, Wave Size: 32, VRAM: 49152 MiB
```
| model                          |       size |     params | backend    | ngl |  n_cpu_moe | type_k | type_v |  fa |         lm |       fitt |            test |                  t/s |
| ------------------------------ | ---------: | ---------: | ---------- | --: | ---------: | -----: | -----: | --: | ---------: | ---------: | --------------: | -------------------: |
| qwen35moe 35B.A3B IQ4_NL - 4.5 bpw |  17.25 GiB |    35.51 B | ROCm       |  99 |          0 |   q8_0 |   q8_0 |   1 |      mlock |       1536 |           pp512 |        570.83 ± 2.53 |
| qwen35moe 35B.A3B IQ4_NL - 4.5 bpw |  17.25 GiB |    35.51 B | ROCm       |  99 |          0 |   q8_0 |   q8_0 |   1 |      mlock |       1536 |           tg128 |         26.74 ± 0.95 |
| qwen35moe 35B.A3B IQ4_NL - 4.5 bpw |  17.25 GiB |    35.51 B | ROCm       |  99 |         28 |   q8_0 |   q8_0 |   1 |      mlock |       1536 |           pp512 |        561.32 ± 1.66 |
| qwen35moe 35B.A3B IQ4_NL - 4.5 bpw |  17.25 GiB |    35.51 B | ROCm       |  99 |         28 |   q8_0 |   q8_0 |   1 |      mlock |       1536 |           tg128 |         26.86 ± 0.91 |

```
llama-bench -ngl 99 -ncmoe 0,28 -p 512 -n 128 -r 3 -ctk q8_0 -ctv q8_0 --load-mode mlock --fit-target 1536 --flash-attn on --batch-size 2048 --ubatch-size 512 -m models/unsloth/Qwen3.6-27B-MTP-GGUF/Qwen3.6-27B-UD-Q4_K_XL.gguf -m models/unsloth/Qwen3.6-35B-A3B-MTP-GGUF/Qwen3.6-35B
-A3B-UD-IQ4_NL.gguf
ggml_cuda_init: found 1 ROCm devices (Total VRAM: 49152 MiB):
  Device 0: AMD Radeon 890M Graphics, gfx1150 (0x1150), VMM: no, Wave Size: 32, VRAM: 49152 MiB
```
| model                          |       size |     params | backend    | ngl |  n_cpu_moe | type_k | type_v |  fa |         lm |       fitt |            test |                  t/s |
| ------------------------------ | ---------: | ---------: | ---------- | --: | ---------: | -----: | -----: | --: | ---------: | ---------: | --------------: | -------------------: |
| qwen35 27B Q4_K - Medium       |  16.67 GiB |    27.32 B | ROCm       |  99 |          0 |   q8_0 |   q8_0 |   1 |      mlock |       1536 |           pp512 |        131.74 ± 0.86 |
| qwen35 27B Q4_K - Medium       |  16.67 GiB |    27.32 B | ROCm       |  99 |          0 |   q8_0 |   q8_0 |   1 |      mlock |       1536 |           tg128 |          4.05 ± 1.15 |
| qwen35 27B Q4_K - Medium       |  16.67 GiB |    27.32 B | ROCm       |  99 |         28 |   q8_0 |   q8_0 |   1 |      mlock |       1536 |           pp512 |        122.71 ± 0.48 |
| qwen35 27B Q4_K - Medium       |  16.67 GiB |    27.32 B | ROCm       |  99 |         28 |   q8_0 |   q8_0 |   1 |      mlock |       1536 |           tg128 |          2.34 ± 0.17 |
| qwen35moe 35B.A3B IQ4_NL - 4.5 bpw |  17.25 GiB |    35.51 B | ROCm       |  99 |          0 |   q8_0 |   q8_0 |   1 |      mlock |       1536 |           pp512 |        415.29 ± 1.19 |
| qwen35moe 35B.A3B IQ4_NL - 4.5 bpw |  17.25 GiB |    35.51 B | ROCm       |  99 |          0 |   q8_0 |   q8_0 |   1 |      mlock |       1536 |           tg128 |         15.13 ± 0.24 |
| qwen35moe 35B.A3B IQ4_NL - 4.5 bpw |  17.25 GiB |    35.51 B | ROCm       |  99 |         28 |   q8_0 |   q8_0 |   1 |      mlock |       1536 |           pp512 |        414.08 ± 4.25 |
| qwen35moe 35B.A3B IQ4_NL - 4.5 bpw |  17.25 GiB |    35.51 B | ROCm       |  99 |         28 |   q8_0 |   q8_0 |   1 |      mlock |       1536 |           tg128 |         15.12 ± 0.27 |

**'performance' profile**

```
llama-bench -ngl 99 -ncmoe 0 -p 512 -n 256 -lzm on,off -r 5 -ctk q8_0 -ctv q8_0 --load-mode mlock --fit-target 1536 --flash-attn on --batch-size 2048 --ubatch-size 512 -m models/unsloth/Qwen3.6-35B-A3B-MTP-GGUF/Qwen3.6-35B-A3B-UD-Q6_K_XL.gguf
ggml_cuda_init: found 1 ROCm devices (Total VRAM: 49152 MiB):
  Device 0: AMD Radeon 890M Graphics, gfx1150 (0x1150), VMM: no, Wave Size: 32, VRAM: 49152 MiB
```
| model                          |       size |     params | backend    | ngl | type_k | type_v |  fa |         lm | lazy_mode  |       fitt |            test |                  t/s |
| ------------------------------ | ---------: | ---------: | ---------- | --: | -----: | -----: | --: | ---------: | ---------- | ---------: | --------------: | -------------------: |
| qwen35moe 35B.A3B Q6_K         |  30.36 GiB |    35.51 B | ROCm       |  99 |   q8_0 |   q8_0 |   1 |      mlock | on         |       1536 |           pp512 |       449.29 ± 17.84 |
| qwen35moe 35B.A3B Q6_K         |  30.36 GiB |    35.51 B | ROCm       |  99 |   q8_0 |   q8_0 |   1 |      mlock | on         |       1536 |           tg256 |         22.05 ± 1.94 |
| qwen35moe 35B.A3B Q6_K         |  30.36 GiB |    35.51 B | ROCm       |  99 |   q8_0 |   q8_0 |   1 |      mlock | off        |       1536 |           pp512 |        442.49 ± 3.05 |
| qwen35moe 35B.A3B Q6_K         |  30.36 GiB |    35.51 B | ROCm       |  99 |   q8_0 |   q8_0 |   1 |      mlock | off        |       1536 |           tg256 |         13.61 ± 1.50 |

```
llama-bench -ngl 99 -ncmoe 0 -p 512 -n 256 -lzm off,on -r 5 -ctk q8_0 -ctv q8_0 --load-mode mlock --fit-target 1536 --flash-attn on --batch-size 2048 --ubatch-size 512 -m models/unsloth/Qwen3.6-35B-A3B-MTP-GGUF/Qwen3.6-35B-A3B-UD-Q6_K_XL.gguf
ggml_cuda_init: found 1 ROCm devices (Total VRAM: 49152 MiB):
  Device 0: AMD Radeon 890M Graphics, gfx1150 (0x1150), VMM: no, Wave Size: 32, VRAM: 49152 MiB
```
| model                          |       size |     params | backend    | ngl | type_k | type_v |  fa |         lm | lazy_mode  |       fitt |            test |                  t/s |
| ------------------------------ | ---------: | ---------: | ---------- | --: | -----: | -----: | --: | ---------: | ---------- | ---------: | --------------: | -------------------: |
| qwen35moe 35B.A3B Q6_K         |  30.36 GiB |    35.51 B | ROCm       |  99 |   q8_0 |   q8_0 |   1 |      mlock | off        |       1536 |           pp512 |       449.11 ± 23.43 |
| qwen35moe 35B.A3B Q6_K         |  30.36 GiB |    35.51 B | ROCm       |  99 |   q8_0 |   q8_0 |   1 |      mlock | off        |       1536 |           tg256 |         22.69 ± 0.75 |
| qwen35moe 35B.A3B Q6_K         |  30.36 GiB |    35.51 B | ROCm       |  99 |   q8_0 |   q8_0 |   1 |      mlock | on         |       1536 |           pp512 |        436.51 ± 8.87 |
| qwen35moe 35B.A3B Q6_K         |  30.36 GiB |    35.51 B | ROCm       |  99 |   q8_0 |   q8_0 |   1 |      mlock | on         |       1536 |           tg256 |         14.05 ± 2.39 |

```
llama-bench -ngl 99 -ncmoe 0 -p 512 -n 256 -lzm off -r 15 -ctk q8_0 -ctv q8_0 --load-mode mlock --fit-target 1536 --flash-attn on --batch-size 2048 --ubatch-size 512 -m models/unsloth/Qwen3.6-35B-A3B-MTP-GGUF/Qwen3.6-35B-A3B-UD-Q6_K_XL.gguf
ggml_cuda_init: found 1 ROCm devices (Total VRAM: 49152 MiB):
  Device 0: AMD Radeon 890M Graphics, gfx1150 (0x1150), VMM: no, Wave Size: 32, VRAM: 49152 MiB
```
| model                          |       size |     params | backend    | ngl | type_k | type_v |  fa |         lm | lazy_mode  |       fitt |            test |                  t/s |
| ------------------------------ | ---------: | ---------: | ---------- | --: | -----: | -----: | --: | ---------: | ---------- | ---------: | --------------: | -------------------: |
| qwen35moe 35B.A3B Q6_K         |  30.36 GiB |    35.51 B | ROCm       |  99 |   q8_0 |   q8_0 |   1 |      mlock | off        |       1536 |           pp512 |        459.10 ± 2.70 |
| qwen35moe 35B.A3B Q6_K         |  30.36 GiB |    35.51 B | ROCm       |  99 |   q8_0 |   q8_0 |   1 |      mlock | off        |       1536 |           tg256 |         16.29 ± 4.52 |
