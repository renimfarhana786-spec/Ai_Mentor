Model Selection and Evaluation
Step 1: Available Hardware and Environment
Before selecting the models, I checked the available system resources to understand which models could be tested in my environment.
Hardware / SoftwareAvailable ResourcesCPU2 vCPUsRAM7.8 GiBAvailable RAMApproximately 4.6–5.7 GiBAvailable Disk Space18 GBGPUNo GPU exposed — nvidia-smi not foundOllamaNot installedPyTorchNot installedTransformersNot installedOperating System: Ubuntu 24.04.5 LTS
Since there is no GPU exposed and the system has only 2 vCPUs, I decided to focus on smaller language models that could potentially run in a CPU-only environment.
Step 2: Model Selection Rules
I used the following conditions while shortlisting the models:
Models should be instruction-tuned (Instruct), rather than base models.
The initial parameter range should be between 1B and 3.8B.
Only models with Apache 2.0 or MIT licenses are considered.
Models should be suitable for testing with the available CPU and RAM.
Smaller models are given priority because of the limited hardware resources.
Step 3: Candidate Models
I checked three models that match the selection requirements. The following table contains their basic details and the revisions used for the comparison.
Date checked: 2026-12-25
Model IDRevisionParametersContext LengthLicenseModel TypeQwen/Qwen3-1.7B70d244cc86ccca08cf5af4e1e306ecf908b1ad5e1.7B32,768Apache 2.0Post-trainedHuggingFaceTB/SmolLM3-3Bfcdab600285a1a9288ed2b08a38e2499bb9cca793.08B64K (up to 128K with YaRN)Apache 2.0Instructmicrosoft/Phi-4-mini-instructcfbefacb99257ffa30c83adab238a50856ac30833.8B128KMITInstruct
For Qwen3, I considered the total parameter count of 1.7B rather than the 1.4B non-embedding parameter count.
Step 4: Model Comparison
I compared the three shortlisted models based on their parameter count, context length, license and model type.
ModelParametersContext LengthLicenseModel TypeQwen3-1.7B1.7B32,768Apache 2.0Post-trainedSmolLM3-3B3.08B64K–128KApache 2.0InstructPhi-4-mini-instruct3.8B128KMITInstruct
All three models fall within the selected parameter range. Qwen3 and SmolLM3 are smaller candidates, while Phi-4-mini-instruct is the largest model in this comparison.
Step 5: Estimated Memory Requirements
I estimated the memory required for each model using 4-bit quantization. As a rough estimate, 1 billion parameters require around 0.5 GB for model weights.
ModelParametersEstimated Weight MemoryQwen3-1.7B1.7B~0.9 GBSmolLM3-3B3.08B~1.5 GBPhi-4-mini-instruct3.8B~1.9 GB
These values are approximate weights-only estimates and have not been measured by running the models. Additional memory will be required for the runtime, KV cache and other processes.
Based on the available RAM, these models are worth considering for testing. However, CPU performance could become a limitation because the environment has only 2 vCPUs.
Step 6: Shortlist, Hold and Reject
After comparing the models and considering the available hardware, I decided on the following order for testing.
Shortlist
Qwen3-1.7B: My first choice because it has the lowest parameter count among the three selected models. I want to start with this model to check how it performs in the CPU-only environment.
SmolLM3-3B: My second choice because it provides another lightweight option for comparison. I also need to consider its six-language limitation.
Hold
Phi-4-mini-instruct: I kept this model on hold because it has 3.8B parameters. I want to test the smaller models first and reconsider this one depending on the available resources and testing results.
Phi-4-mini-instruct's default flash attention targets NVIDIA GPUs; a CPU run may need eager attention or a GGUF build. To be tested in Phase 4 if reconsidered — not assumed.
Reject
Models with 7B or more parameters: I excluded these from the initial selection because they may require more resources than my current environment can comfortably provide.
Base models: I excluded base models because the project requires instruction-following capabilities.
Models with other licenses: Models with licenses outside Apache 2.0 and MIT, including gated models, are excluded from the initial selection.
Step 7: Things to Verify During Testing
Some important details cannot be confirmed through model specifications alone. I will check them during the actual testing phase.
Actual inference speed on the available CPU.
Memory usage while the model is running.
JSON output quality and consistency.
Whether the model can handle the required tasks reliably.
Whether thinking mode affects response time or structured JSON output.
Both Qwen3-1.7B and SmolLM3-3B support thinking behaviour, which can affect response latency and JSON output. During Phase 4, I must record whether thinking mode is enabled or disabled for every test run.
Final Decision
For the initial testing, I selected Qwen3-1.7B and SmolLM3-3B as the two main candidates. Phi-4-mini-instruct will remain on hold for now.
I have not measured their actual speed, memory usage under load or JSON quality yet. These details will be checked during the next phase before making the final model selection.