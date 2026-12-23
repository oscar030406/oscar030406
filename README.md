### Oscar Lin

Undergraduate at Nanjing University of Posts and Telecommunications. I work on LLM serving: tool-call parsers, benchmarks and request scheduling. I also work on sandboxes for agents.

**Merged upstream**

- [vllm-project/vllm#76272](https://github.com/vllm-project/vllm/pull/76272): in the Rust frontend, a Gemma 4 tool argument such as `1e-05` now arrives as a number and not as a string
- [xorbitsai/inference](https://github.com/xorbitsai/inference), the tool-call parsers:
  - [#6713](https://github.com/xorbitsai/inference/pull/6713): the Qwen and GLM-5 parsers no longer cut off a call when an argument contains `</tool_call>`
  - [#6554](https://github.com/xorbitsai/inference/pull/6554): six parsers now decode Python values such as `True`, `None` and dictionaries, which some chat templates write, when the tool's schema calls for them
- [modelscope/evalscope](https://github.com/modelscope/evalscope), the benchmark client:
  - [#2486](https://github.com/modelscope/evalscope/pull/2486): on Python 3.12 and later, the time to first token (TTFT) at 256 parallel requests was 77 to 85 ms and is now 55 to 58 ms, because reading results no longer blocks the event loop
  - [#2088](https://github.com/modelscope/evalscope/pull/2088): each request no longer adds two thread-pool lookups to its TTFT
  - [#2523](https://github.com/modelscope/evalscope/pull/2523): the report shows the input token throughput, which was always 0
- [llm-d/llm-d-inference-sim#1080](https://github.com/llm-d/llm-d-inference-sim/pull/1080): the simulated delay between tokens no longer drifts. An output of 1,001 tokens at 2 ms each took about 2.2 s and now takes 2.00 s
- [containerd/overlaybd#495](https://github.com/containerd/overlaybd/pull/495): three command-line tools no longer crash at startup when the default config file is missing
- [redd34/canitoolcall](https://github.com/redd34/canitoolcall), a conformance suite for tool-call parsers:
  - [#107](https://github.com/redd34/canitoolcall/pull/107) and [#112](https://github.com/redd34/canitoolcall/pull/112): a test engine for vLLM's Rust frontend, which needs no model. It runs 549 fixtures through the released server
  - [#42](https://github.com/redd34/canitoolcall/pull/42) and [#47](https://github.com/redd34/canitoolcall/pull/47): test fixtures for tool calls that a token limit cuts off

**In review**

- Tool-call parsers that lose or change arguments: [SGLang](https://github.com/sgl-project/sglang/pull/59180), [LMDeploy](https://github.com/InternLM/lmdeploy/pull/5366), [mlx-vlm](https://github.com/Neywa-Labs/mlx-vlm/pull/3014), [vllm-mlx](https://github.com/waybarrios/vllm-mlx/pull/892), [smg](https://github.com/smg-project/smg/pull/12877), [XGrammar](https://github.com/mlc-ai/xgrammar/pull/1202)
- vLLM parsers that drop model output: [#67491](https://github.com/vllm-project/vllm/pull/67491), [#67496](https://github.com/vllm-project/vllm/pull/67496), [#67509](https://github.com/vllm-project/vllm/pull/67509)
- TTFT errors in benchmark clients: [vLLM](https://github.com/vllm-project/vllm/pull/67624), [SGLang](https://github.com/sgl-project/sglang/pull/50505), [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM/pull/22283), [InferenceX](https://github.com/SemiAnalysisAI/InferenceX/pull/5088). Several of them share one cause in [aiohttp](https://github.com/aio-libs/aiohttp/pull/14380)
- Agent sandboxes and environments: file moves across mounts in [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox/pull/3780), version locks in [OpenEnv](https://github.com/openenv/OpenEnv/pull/1873), host setup in [AgentENV](https://github.com/kvcache-ai/AgentENV/pull/656)

**Projects**

- [museum-of-attention](https://github.com/oscar030406/museum-of-attention): a walk through the history of attention modules, 2014–2026 ([website](https://attention.chenmingkun.cn))
- [math-conjecture-blitz](https://github.com/oscar030406/math-conjecture-blitz): proofs and counterexamples for open conjectures, worked out with language models and checked with Lean 4 and scripts

**Research**

- Y. Guo, Z. Lin, C. Huo, Y. Song. [Prediction-Driven Non-Preemptive Scheduling with Bounded Overtaking: A Per-Job Wait Guarantee](https://doi.org/10.3390/math14214020). *Mathematics* 2026, 14(21), 4020. A guard around any scheduler keeps each job's extra wait over first-come first-served within a chosen limit, even when the predictions are wrong. Code, data and Lean 4 proofs: [spjf-guard](https://github.com/oscar030406/spjf-guard), [Zenodo](https://doi.org/10.5281/zenodo.23035899)
- Y. Guo, Z. Lin, Y. Song. [A Heterogeneous Graph Transformer Soft Sensor for Early Student Performance Prediction: Testing the Value of Multi-Source Graph Fusion](https://doi.org/10.3390/s26227160). *Sensors* 2026, 26(22), 7160. On seven course modules, the graph model beat two other graph networks, but not logistic regression or a temporal graph network. Code and data: [student-soft-sensor](https://github.com/oscar030406/student-soft-sensor), [Zenodo](https://doi.org/10.5281/zenodo.23734946)
