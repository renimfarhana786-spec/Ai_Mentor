# Model Selection and Evaluation

## Step 1: Available Hardware and Environment

Before selecting the models, I checked the available system resources to understand which models could be tested in my environment.

| Hardware / Software | Available Resources |
|---|---|
| CPU | 2 vCPUs |
| RAM | 7.8 GiB |
| Available RAM | Approximately 4.6–5.7 GiB |
| Available Disk Space | 18 GB |
| GPU | No GPU exposed — `nvidia-smi` not found |
| Operating System | Ubuntu 24.04.5 LTS (verified in Phase 1) |
| Ollama | Not installed |
| PyTorch | Not installed |
| Transformers | Not installed |

Since no GPU is exposed and the system has only 2 vCPUs, I decided to focus on smaller language models that could potentially run in a CPU-only environment.

## Step 2: Model Selection Rules

I used the following conditions while shortlisting the models:

- Models should support instruction-following tasks. Instruct models are preferred, but post-trained conversational models with documented instruction-following capabilities can also be considered.
- The initial parameter range should be between 1B and 3.8B.
- Only models with Apache 2.0 or MIT licenses are considered.
- Models should be suitable for testing with the available CPU and RAM.
- Smaller models are given priority because of the limited hardware resources.

## Step 3: Candidate Models

I checked three models for the project. The following table contains their basic details and the revisions used for the comparison.

**Date checked:** 2026-12-25

| Model ID | Revision | Parameters | Context Length | License | Model Type / Training Stage |
|---|---|---:|---:|---|---|
| `Qwen/Qwen3-1.7B` | `70d244cc86ccca08cf5af4e1e306ecf908b1ad5e` | 1.7B | 32,768 | Apache 2.0 | Pretraining & Post-training (Post-trained) |
| `HuggingFaceTB/SmolLM3-3B` | `fcdab600285a1a9288ed2b08a38e2499bb9cca79` | 3.08B | 64K (up to 128K with YaRN) | Apache 2.0 | Instruct |
| `microsoft/Phi-4-mini-instruct` | `cfbefacb99257ffa30c83adab238a50856ac3083` | 3.8B | 128K | MIT | Instruct |

For Qwen3, I used the total parameter count of 1.7B rather than the 1.4B non-embedding parameter count. Its official model card describes the training stage as Pretraining & Post-training.

## Step 4: Model Comparison

I compared the three models based on their parameter count, context length, license and training type.

| Model | Parameters | Context Length | License | Model Type |
|---|---:|---:|---|---|
| Qwen3-1.7B | 1.7B | 32,768 | Apache 2.0 | Pretraining & Post-training |
| SmolLM3-3B | 3.08B | 64K–128K | Apache 2.0 | Instruct |
| Phi-4-mini-instruct | 3.8B | 128K | MIT | Instruct |

All three models fall within the selected parameter range. Qwen3 is a post-trained model, while SmolLM3 and Phi-4-mini-instruct are identified as Instruct models.

## Step 5: Estimated Memory Requirements

I estimated the memory required for each model using 4-bit quantization. As a rough estimate, 1 billion parameters require around 0.5 GB for model weights.

| Model | Parameters | Calculation | Estimated Weight Memory |
|---|---:|---:|---:|
| Qwen3-1.7B | 1.7B | 1.7 × 0.5 | ~0.9 GB |
| SmolLM3-3B | 3.08B | 3.08 × 0.5 | ~1.5 GB |
| Phi-4-mini-instruct | 3.8B | 3.8 × 0.5 | ~1.9 GB |

These values are approximate weights-only estimates and have not been measured by running the models. Additional memory will be required for the runtime, KV cache and other processes.

Based on the available RAM, these models are worth considering for testing. However, CPU performance could become a limitation because the environment has only 2 vCPUs.

## Step 6: Shortlist, Hold and Reject

After comparing the models and considering the available hardware, I decided on the following order for testing.

### Shortlist

1. **Qwen3-1.7B:** My first choice because it has the lowest parameter count among the three selected models. I want to start with this model to check how it performs in the CPU-only environment.

2. **SmolLM3-3B:** My second choice because it provides another lightweight option for comparison. I also need to consider its six natively supported languages on the official model card: English, French, Spanish, German, Italian and Portuguese.

### Hold

- **Phi-4-mini-instruct:** I kept this model on hold because it has 3.8B parameters. I want to test the smaller models first and reconsider this one depending on the available resources and testing results.

- Phi-4-mini-instruct's default flash attention targets NVIDIA GPUs; a CPU run may need eager attention or a GGUF build. To be tested in Phase 4 if reconsidered — not assumed.

### Reject

- **Models with 7B or more parameters:** I excluded these from the initial selection because they may require more resources than my current environment can comfortably provide.
- **Base models:** I excluded base models because the project requires instruction-following capabilities.
- **Models with other or gated licenses:** Models with licenses outside Apache 2.0 and MIT, including gated models, are excluded from the initial selection.

## Step 7: Things to Verify During Testing

Some important details cannot be confirmed through model specifications alone. I will check them during the actual testing phase.

- Actual inference speed on the available CPU.
- Memory usage while the model is running.
- JSON output quality and consistency.
- Whether the model can handle the required tasks reliably.
- Whether thinking mode affects response time or structured JSON output.

Both Qwen3-1.7B and SmolLM3-3B support thinking and non-thinking modes according to their official model cards. Qwen3 uses the `enable_thinking` setting, while SmolLM3 supports `/think` and `/no_think` prompts. During Phase 4, I will record the thinking-mode setting for every test run to check whether it affects response time and JSON output.

## Final Decision

For the initial testing, I selected **Qwen3-1.7B and SmolLM3-3B** as the two main candidates. Phi-4-mini-instruct will remain on hold for now.

I have not measured their actual speed, memory usage under load or JSON quality yet. These details will be checked during Phase 4 before making the final model selection.