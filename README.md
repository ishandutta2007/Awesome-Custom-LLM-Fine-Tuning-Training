# Awesome-Custom-LLM-Fine-Tuning-Training

# Top Custom LLM Fine-Tuning & Training Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Supervised Fine-Tuning (SFT), LoRA / QLoRA Adapters, RLHF / GRPO / DPO Alignment, Distributed Multi-Node Pre-Training & Synthetic Dataset Curation*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Custom LLM Fine-Tuning & Training**. These tools adapt open-weight and frontier foundation models to domain-specific tasks via Supervised Fine-Tuning (SFT), Parameter-Efficient Fine-Tuning (LoRA/QLoRA/DoRA), Reinforcement Learning from Human Feedback or Verifiable Rewards (RLHF, DPO, ORPO, GRPO), distributed FSDP/DeepSpeed cluster orchestration, and automated synthetic dataset generation.

**Examples** include Databricks Mosaic AI Model Training, Anyscale, Modal, Together AI, Fireworks AI, Lamini, Predibase, OpenPipe, Weights & Biases, and RunPod (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for high-speed single/multi-GPU fine-tuning (`Unsloth`, `LLaMA-Factory`, `Axolotl`, `torchtune`, `TRL`), large-scale distributed pre-training & RL (`DeepSpeed`, `Megatron-LM`, `veRL`, `OpenRLHF`, `TorchTitan`), synthetic dataset & evaluation pipelines (`Distilabel`, `NeMo Curator`, `lm-evaluation-harness`), and experiment tracking (`MLflow`, `SkyPilot`) — ideal for ML engineers, AI researchers, and organizations training sovereign custom language models.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Databricks Mosaic AI Model Training](https://databricks.com)**  
  Enterprise LLM pre-training, continued pre-training, and supervised fine-tuning service backed by Unity Catalog governance, automated GPU cluster scaling, and MLflow lineage.

- **[Together AI (Fine-Tuning & Custom Models)](https://together.ai)**  
  Cloud AI acceleration platform offering serverless and dedicated full-parameter or LoRA fine-tuning, DPO alignment, and instant high-throughput deployment on custom clusters.

- **[Fireworks AI](https://fireworks.ai)**  
  Low-latency generative AI inference and fine-tuning platform supporting rapid LoRA training, multi-LoRA hot-swapping, and reinforcement fine-tuning at scale.

- **[Predibase](https://predibase.com)**  
  Managed fine-tuning and serving platform built atop open-source Ludwig and LoRAX, enabling teams to train specialized small language models and serve hundreds of adapters on a single GPU.

- **[Anyscale](https://anyscale.com)**  
  Managed Ray compute platform built by the creators of Ray for scaling distributed LLM fine-tuning, RLHF post-training, and batch inference across multi-cloud GPU clusters.

- **[Modal](https://modal.com)**  
  Serverless cloud compute platform allowing AI engineers to run custom PyTorch, Unsloth, Axolotl, and vLLM fine-tuning jobs on H100/B200 GPUs directly from Python decorators.

- **[OpenPipe](https://openpipe.ai)**  
  End-to-end LLM fine-tuning and RL optimization platform that captures production prompt/completion logs, curates datasets, and distills expensive frontier prompts into fast fine-tuned models.

- **[Lamini](https://lamini.ai)**  
  Enterprise LLM platform specializing in Memory Tuning and massive Mixture-of-Memory-Experts (MoME) fine-tuning to eliminate hallucinations on proprietary enterprise data.

- **[Weights & Biases (W&B Training & Weave)](https://wandb.ai)**  
  AI developer platform providing real-time loss/gradient telemetry, hyperparameter sweeps, model artifact versioning, and trace evaluation for LLM training runs.

- **[RunPod](https://runpod.io)**  
  Cloud GPU infrastructure platform offering on-demand and serverless H100/A100/RTX clusters with one-click templates for Axolotl, LLaMA-Factory, and Unsloth training.

## Open-Source GitHub Projects

- **[Unsloth](https://github.com)**  
  Ultra-fast open-source LLM fine-tuning and reinforcement learning framework delivering 2x–5x faster training and up to 70% less VRAM usage via custom Triton kernels with zero accuracy loss.

- **[LLaMA-Factory](https://github.com)**  
  Unified, zero-code WebUI and CLI fine-tuning platform supporting 100+ open-weight LLMs/VLMs across SFT, LoRA, QLoRA, DPO, PPO, KTO, and ORPO with DeepSpeed/FSDP.

- **[Axolotl](https://github.com)**  
  YAML-driven post-training harness streamlining multi-GPU fine-tuning, sequence packing, FlashAttention-2/3, QLoRA, DPO, and GRPO across Hugging Face architectures.

- **[TRL (Transformer Reinforcement Learning — Hugging Face)](https://github.com)**  
  Full-stack post-training library providing `SFTTrainer`, `DPOTrainer`, `GRPOTrainer`, `PPOTrainer`, and reward modeling natively integrated with Transformers and PEFT.

- **[PEFT (Parameter-Efficient Fine-Tuning — Hugging Face)](https://github.com)**  
  Foundational library implementing LoRA, QLoRA, DoRA, AdaLoRA, IA3, and prefix-tuning so massive language models can be adapted on consumer and enterprise GPUs.

- **[torchtune (PyTorch Native)](https://github.com)**  
  Official PyTorch-native library offering clean, hackable, memory-efficient recipes for fine-tuning, quantizing (QAT), and post-training Llama, Qwen, Gemma, and Mistral models.

- **[DeepSpeed (Microsoft)](https://github.com)**  
  Deep learning optimization library powering billion- and trillion-parameter distributed training via ZeRO Stage 1/2/3 memory partitioning, CPU/NVMe offloading, and 3D parallelism.

- **[veRL (Volcano Engine Reinforcement Learning — ByteDance)](https://github.com)**  
  Flexible, production-grade RLHF and GRPO post-training framework built on HybridFlow combining FSDP/Megatron training with vLLM/SGLang high-throughput rollout generation.

- **[OpenRLHF](https://github.com)**  
  High-performance open-source RLHF framework built on Ray, vLLM, and DeepSpeed supporting scalable PPO, DPO, GRPO, and iterative reward-model training.

- **[NVIDIA Megatron-LM](https://github.com)** & **[NeMo Framework](https://github.com)**  
  GPU-optimized distributed pre-training and post-training frameworks implementing tensor, pipeline, context, and expert parallelism (MoE) at multi-thousand GPU scale.

- **[TorchTitan (PyTorch)](https://github.com)**  
  PyTorch-native platform for large-scale generative AI pre-training demonstrating clean 4D parallelism (`FSDP2`, Tensor Parallel, Pipeline Parallel, Context Parallel) and Float8 training.

- **[SkyPilot](https://github.com)**  
  Cloud-agnostic ML infrastructure broker that automatically provisions the cheapest available GPUs across AWS, GCP, Azure, Lambda, and RunPod for spot-resilient training jobs.

- **[Distilabel (Argilla)](https://github.com)**  
  Open-source framework for synthetic data generation and AI feedback pipelines, building high-quality SFT instruction datasets and DPO preference pairs using teacher LLMs.

- **[bitsandbytes](https://github.com)**  
  Lightweight Python wrapper around custom CUDA/ROCm kernels enabling 8-bit and 4-bit NormalFloat (`NF4`) quantization and paged optimizers essential for QLoRA fine-tuning.

- **[LitGPT (Lightning AI)](https://github.com)**  
  Hackable, self-contained collection of 20+ open-weight LLM architectures with clean PyTorch Lightning recipes for pre-training, LoRA/Adapter fine-tuning, and quantization.

- **[MergeKit](https://github.com)**  
  Toolkit for merging pre-trained and fine-tuned language models using SLERP, TIES, DARE, and frankenmerging techniques without additional GPU training compute.

- **[LM Evaluation Harness (EleutherAI)](https://github.com)**  
  The industry-standard unified benchmarking framework for evaluating fine-tuned models across 200+ academic, reasoning, coding, and safety benchmarks.

- **[MLflow](https://github.com)**  
  Open-source ML lifecycle platform tracking fine-tuning hyperparameters, loss curves, adapter checkpoints, and model registry lineage across local and cloud clusters.

### Additional Strong Open-Source Options

- **[Ray (Ray Train)](https://github.com)** for orchestrating fault-tolerant, multi-node distributed PyTorch and DeepSpeed fine-tuning workers.
- **[FlashAttention](https://github.com)** and **[Liger-Kernel (LinkedIn)](https://github.com)** for fused Triton/CUDA kernels that dramatically accelerate LLM training throughput and cut peak memory.
- **[vLLM](https://github.com)** and **[LoRAX (Predibase)](https://github.com)** for serving hundreds of dynamically loaded fine-tuned LoRA adapters on a single GPU.
- **[Argilla](https://github.com)** for human-in-the-loop dataset curation, preference annotation, and prompt/response quality auditing before SFT/DPO training.
- **[llama.cpp](https://github.com)** for converting and quantizing fine-tuned Safetensors checkpoints into GGUF format for local CPU/edge inference.
