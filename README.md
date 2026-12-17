### Oscar Lin

Undergraduate at Nanjing University of Posts and Telecommunications. I work on LLM serving and its benchmarks, request scheduling, and sandboxes for agents.

**Merged upstream**

- [containerd/overlaybd#495](https://github.com/containerd/overlaybd/pull/495): three command-line tools no longer crash at startup when the default config file is missing
- [modelscope/evalscope#2088](https://github.com/modelscope/evalscope/pull/2088): the benchmark no longer adds two thread-pool lookups to the time to first token (TTFT) of each request
- [redd34/canitoolcall#42](https://github.com/redd34/canitoolcall/pull/42) and [#47](https://github.com/redd34/canitoolcall/pull/47): test fixtures for tool calls that a token limit cuts off

**In review**

- TTFT errors in benchmark clients: [vLLM](https://github.com/vllm-project/vllm/pull/67624), [SGLang](https://github.com/sgl-project/sglang/pull/50505), [TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM/pull/22283), [InferenceX](https://github.com/SemiAnalysisAI/InferenceX/pull/5088), [evalscope](https://github.com/modelscope/evalscope/pull/2486). Several of them share one cause in [aiohttp](https://github.com/aio-libs/aiohttp/pull/14380)
- Agent sandboxes and environments: file moves across mounts in [OpenSandbox](https://github.com/opensandbox-group/OpenSandbox/pull/3780), version locks in [OpenEnv](https://github.com/openenv/OpenEnv/pull/1873), host setup in [AgentENV](https://github.com/kvcache-ai/AgentENV/pull/656)
- vLLM parsers that drop model output: [#67491](https://github.com/vllm-project/vllm/pull/67491), [#67496](https://github.com/vllm-project/vllm/pull/67496), [#67509](https://github.com/vllm-project/vllm/pull/67509)

**Projects**

- [bench-truth](https://github.com/oscar030406/bench-truth): a streaming server with known timings, to measure how accurate LLM serving benchmarks are. With a true TTFT of 51 ms, five clients reported 72 to 144 ms when 256 requests of equal length ran in step. With mixed lengths, the error of the two clients that I tested again was about 1 ms.
- [parser-conformance](https://github.com/oscar030406/parser-conformance): conformance checks that find bugs in vLLM's tool-call and reasoning parsers, with vLLM's own tests as seeds
- [museum-of-attention](https://github.com/oscar030406/museum-of-attention): a walk through the history of attention modules, 2014–2026 ([website](https://attention.chenmingkun.cn))
- [math-conjecture-blitz](https://github.com/oscar030406/math-conjecture-blitz): proofs and counterexamples for open conjectures, worked out with language models and checked with Lean 4 and scripts

**Research**

- Y. Guo, Z. Lin, C. Huo, Y. Song. [Prediction-Driven Non-Preemptive Scheduling with Bounded Overtaking: A Per-Job Wait Guarantee](https://doi.org/10.3390/math14214020). *Mathematics* 2026, 14(21), 4020. A guard around any scheduler keeps each job's extra wait over first-come first-served within a chosen limit, even when the predictions are wrong. Code, data and Lean 4 proofs: [spjf-guard](https://github.com/oscar030406/spjf-guard), [Zenodo](https://doi.org/10.5281/zenodo.23035899)
- Y. Guo, Z. Lin, Y. Song. [A Heterogeneous Graph Transformer Soft Sensor for Early Student Performance Prediction: Testing the Value of Multi-Source Graph Fusion](https://doi.org/10.3390/s26227160). *Sensors* 2026, 26(22), 7160. On seven course modules, the graph model beat two other graph networks, but not logistic regression or a temporal graph network. Code and data: [student-soft-sensor](https://github.com/oscar030406/student-soft-sensor), [Zenodo](https://doi.org/10.5281/zenodo.23734946)
