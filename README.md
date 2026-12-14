![Awesome Custom LLM Fine-Tuning & Training](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" />
  <img src="https://img.shields.io/badge/Last%20Updated-December%202026-blue.svg?style=flat-square" alt="Last Updated" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Custom LLM Fine-Tuning & Training

## 🧠 Top Custom LLM Fine-Tuning & Training Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects for LLM Fine-Tuning, Post-Training, and Distributed Model Training**  

*Focused on Supervised Fine-Tuning (SFT), LoRA / QLoRA / DoRA Adapters, RLHF / GRPO / DPO / ORPO Alignment, Distributed Multi-Node Pre-Training & Synthetic Dataset Curation*  

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Custom LLM Fine-Tuning & Training**. These tools adapt open-weight and frontier foundation models to domain-specific tasks via Supervised Fine-Tuning (SFT), Parameter-Efficient Fine-Tuning (LoRA/QLoRA/DoRA), Reinforcement Learning from Human Feedback or Verifiable Rewards (RLHF, DPO, ORPO, GRPO), distributed FSDP/DeepSpeed cluster orchestration, and automated synthetic dataset generation.

> 💡 **Contributions welcome!** Open a PR to add or update entries. Keep descriptions factual and link to official sites.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

---

## 📊 Sector Overview & Market Dynamics

The global **Custom LLM Fine-Tuning & AI Model Training** market is estimated at **$15B–$25B+ in 2026** (spanning managed fine-tuning platforms, serverless GPU clouds, and enterprise post-training infrastructure), growing rapidly as organizations shift from generic frontier APIs to specialized, domain-tuned open-weight models. The sector is **moderately concentrated at the top**—with hyperscale/unicorn platforms like Databricks, Fireworks AI, Modal, and Together AI capturing the majority of enterprise ARR—while remaining **vibrantly fragmented** across specialized open-source frameworks, RLHF/GRPO toolkits, and developer-first GPU clouds.

---

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Databricks Mosaic AI Model Training](https://databricks.com)** | Enterprise LLM pre-training, continued pre-training, and supervised fine-tuning service backed by Unity Catalog governance, automated GPU cluster scaling, and MLflow lineage. | Starts at ~$0.07/DBU (per-second billing) + underlying cloud GPU costs | 14-day free trial with up to $400 in platform credits (no credit card required); Community Edition free forever for basic learning | $190B valuation ($7B+ ARR) |
| **[Fireworks AI](https://fireworks.ai)** | Low-latency generative AI inference and fine-tuning platform supporting rapid LoRA training, multi-LoRA hot-swapping, and reinforcement fine-tuning at scale. | Starts at ~$0.50 per 1M training tokens (LoRA SFT); Dedicated GPUs from ~$8.00/hr; Developer plans from $8–$10/mo | No permanent free tier; promotional sign-up credits and zero-cost training windows for select newly released models | $17.5B valuation ($1.0B–$1.3B ARR) |
| **[Modal](https://modal.com)** | Serverless cloud compute platform allowing AI engineers to run custom PyTorch, Unsloth, Axolotl, and vLLM fine-tuning jobs on H100/B200 GPUs directly from Python decorators. | Starter: $0/mo + per-second compute; Team: $250/mo + compute | Free forever Starter tier: $30/mo in free compute credits, up to 3 seats, 250 containers, 10 GPU concurrency, 1 TiB/mo egress | $15.8B valuation ($1B+ ARR) |
| **[Together AI (Fine-Tuning & Custom Models)](https://together.ai)** | Cloud AI acceleration platform offering serverless and dedicated full-parameter or LoRA fine-tuning, DPO alignment, and instant high-throughput deployment on custom clusters. | Starts at ~$8–$12+ per 1M training tokens (min. $15 prepaid credit purchase) | No permanent free tier; Startup Accelerator grants up to $15,000–$50,000 in credits for qualifying startups | $8.3B valuation ($1.15B+ ARR) |
| **[Weights & Biases (W&B Training & Weave)](https://wandb.ai)** | AI developer platform providing real-time loss/gradient telemetry, hyperparameter sweeps, model artifact versioning, and trace evaluation for LLM training runs. | Pro: $60/mo; Enterprise: ~$315–$400+/seat/mo | Free forever Personal tier: capped at 5 seats and 5 GB storage | $1.3B valuation ($60M+ ARR) |
| **[Anyscale](https://anyscale.com)** | Managed Ray compute platform built by the creators of Ray for scaling distributed LLM fine-tuning, RLHF post-training, and batch inference across multi-cloud GPU clusters. | Starts at ~$0.0135/hr for baseline CPU nodes + GPU instance rates | No permanent free tier; $100–$500 in promotional credits for new accounts | $1.0B–$1.38B valuation (~$100M est. revenue) |
| **[RunPod](https://runpod.io)** | Cloud GPU infrastructure platform offering on-demand and serverless H100/A100/RTX clusters with one-click templates for Axolotl, LLaMA-Factory, and Unsloth training. | Community Cloud from ~$0.16/hr (RTX A5000); Secure Cloud from ~$0.27/hr; Storage $0.05–$0.20/GB/mo | No permanent free tier; occasional ~$10 promotional sign-up credits | $1.0B valuation ($325M+ ARR) |
| **[Predibase](https://predibase.com)** | Managed fine-tuning and serving platform built atop open-source Ludwig and LoRAX, enabling teams to train specialized small language models and serve hundreds of adapters on a single GPU. | Usage-based compute & training token pricing (custom/resource-allocated) | 14-day (2-week) free trial for evaluating fine-tuning and serving | ~$100M–$500M est. acquisition valuation (acquired by Rubrik; ~$4M ARR) |
| **[Lamini](https://lamini.ai)** | Enterprise LLM platform specializing in Memory Tuning and massive Mixture-of-Memory-Experts (MoME) fine-tuning to eliminate hallucinations on proprietary enterprise data. | Pro: $99/mo; On-Demand pay-as-you-go & Reserved per-GPU tiers | Free trial with ~$300 in introductory credits and limited free API access | ~$100M–$250M est. valuation (~$1M+ est. ARR) |
| **[OpenPipe](https://openpipe.ai)** | End-to-end LLM fine-tuning and RL optimization platform that captures production prompt/completion logs, curates datasets, and distills expensive frontier prompts into fast fine-tuned models. | Usage-based per 1M training tokens & hosted inference | Free forever tier for initial request logs and public playground dataset testing | $6.7M funding raised (acquired by CoreWeave; est. multi-million ARR) |

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending).*

- **[Transformers (Hugging Face)](https://github.com/huggingface/transformers)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/transformers?style=social&color=white)](https://github.com/huggingface/transformers/stargazers)  
  Foundational model-definition and training framework providing standardized architectures, tokenizers, and `Trainer` APIs for pre-training and fine-tuning thousands of open-weight LLMs.

- **[llama.cpp](https://github.com/ggml-org/llama.cpp)** [![GitHub_Stars](https://img.shields.io/github/stars/ggml-org/llama.cpp?style=social&color=white)](https://github.com/ggml-org/llama.cpp/stargazers)  
  High-performance C/C++ inference and quantization engine for converting fine-tuned Safetensors checkpoints into GGUF format for local CPU/edge deployment.

- **[vLLM](https://github.com/vllm-project/vllm)** [![GitHub_Stars](https://img.shields.io/github/stars/vllm-project/vllm?style=social&color=white)](https://github.com/vllm-project/vllm/stargazers)  
  High-throughput, memory-efficient LLM serving engine with PagedAttention and multi-LoRA adapter serving, widely used for both inference and RLHF/GRPO rollout generation.

- **[Unsloth](https://github.com/unslothai/unsloth)** [![GitHub_Stars](https://img.shields.io/github/stars/unslothai/unsloth?style=social&color=white)](https://github.com/unslothai/unsloth/stargazers)  
  Ultra-fast open-source LLM fine-tuning and reinforcement learning framework delivering 2x–5x faster training and up to 70% less VRAM usage via custom Triton kernels with zero accuracy loss.

- **[LLaMA-Factory](https://github.com/hiyouga/LLaMA-Factory)** [![GitHub_Stars](https://img.shields.io/github/stars/hiyouga/LLaMA-Factory?style=social&color=white)](https://github.com/hiyouga/LLaMA-Factory/stargazers)  
  Unified, zero-code WebUI and CLI fine-tuning platform supporting 100+ open-weight LLMs/VLMs across SFT, LoRA, QLoRA, DPO, PPO, KTO, and ORPO with DeepSpeed/FSDP.

- **[Ray (Ray Train)](https://github.com/ray-project/ray)** [![GitHub_Stars](https://img.shields.io/github/stars/ray-project/ray?style=social&color=white)](https://github.com/ray-project/ray/stargazers)  
  Distributed compute framework for orchestrating fault-tolerant, multi-node PyTorch, DeepSpeed, and RLHF fine-tuning workers at scale.

- **[DeepSpeed (Microsoft)](https://github.com/microsoft/DeepSpeed)** [![GitHub_Stars](https://img.shields.io/github/stars/microsoft/DeepSpeed?style=social&color=white)](https://github.com/microsoft/DeepSpeed/stargazers)  
  Deep learning optimization library powering billion- and trillion-parameter distributed training via ZeRO Stage 1/2/3 memory partitioning, CPU/NVMe offloading, and 3D parallelism.

- **[llm.c](https://github.com/karpathy/llm.c)** [![GitHub_Stars](https://img.shields.io/github/stars/karpathy/llm.c?style=social&color=white)](https://github.com/karpathy/llm.c/stargazers)  
  Minimalist, pure C/CUDA implementation for pre-training and fine-tuning LLMs (such as GPT-2 and Llama 3) without heavy Python framework overhead.

- **[MLflow](https://github.com/mlflow/mlflow)** [![GitHub_Stars](https://img.shields.io/github/stars/mlflow/mlflow?style=social&color=white)](https://github.com/mlflow/mlflow/stargazers)  
  Open-source ML lifecycle platform tracking fine-tuning hyperparameters, loss curves, adapter checkpoints, and model registry lineage across local and cloud clusters.

- **[FlashAttention](https://github.com/Dao-AILab/flash-attention)** [![GitHub_Stars](https://img.shields.io/github/stars/Dao-AILab/flash-attention?style=social&color=white)](https://github.com/Dao-AILab/flash-attention/stargazers)  
  IO-aware exact attention CUDA kernels that dramatically accelerate LLM training throughput and reduce memory footprint on modern GPUs.

- **[veRL (Volcano Engine Reinforcement Learning — ByteDance)](https://github.com/volcengine/verl)** [![GitHub_Stars](https://img.shields.io/github/stars/volcengine/verl?style=social&color=white)](https://github.com/volcengine/verl/stargazers)  
  Flexible, production-grade RLHF and GRPO post-training framework built on HybridFlow combining FSDP/Megatron training with vLLM/SGLang high-throughput rollout generation.

- **[PEFT (Parameter-Efficient Fine-Tuning — Hugging Face)](https://github.com/huggingface/peft)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/peft?style=social&color=white)](https://github.com/huggingface/peft/stargazers)  
  Foundational library implementing LoRA, QLoRA, DoRA, AdaLoRA, IA3, and prefix-tuning so massive language models can be adapted on consumer and enterprise GPUs.

- **[TRL (Transformer Reinforcement Learning — Hugging Face)](https://github.com/huggingface/trl)** [![GitHub_Stars](https://img.shields.io/github/stars/huggingface/trl?style=social&color=white)](https://github.com/huggingface/trl/stargazers)  
  Full-stack post-training library providing `SFTTrainer`, `DPOTrainer`, `GRPOTrainer`, `PPOTrainer`, and reward modeling natively integrated with Transformers and PEFT.

- **[NVIDIA NeMo Framework](https://github.com/NVIDIA/NeMo)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/NeMo?style=social&color=white)](https://github.com/NVIDIA/NeMo/stargazers)  
  End-to-end cloud-native framework for building, customizing, and deploying generative AI models with Megatron Core, NeMo Curator, and RLHF/DPO alignment.

- **[NVIDIA Megatron-LM](https://github.com/NVIDIA/Megatron-LM)** [![GitHub_Stars](https://img.shields.io/github/stars/NVIDIA/Megatron-LM?style=social&color=white)](https://github.com/NVIDIA/Megatron-LM/stargazers)  
  GPU-optimized distributed pre-training and post-training library implementing tensor, pipeline, context, and expert parallelism (MoE) at multi-thousand GPU scale.

- **[LM Evaluation Harness (EleutherAI)](https://github.com/EleutherAI/lm-evaluation-harness)** [![GitHub_Stars](https://img.shields.io/github/stars/EleutherAI/lm-evaluation-harness?style=social&color=white)](https://github.com/EleutherAI/lm-evaluation-harness/stargazers)  
  The industry-standard unified benchmarking framework for evaluating fine-tuned models across 200+ academic, reasoning, coding, and safety benchmarks.

- **[LitGPT (Lightning AI)](https://github.com/Lightning-AI/litgpt)** [![GitHub_Stars](https://img.shields.io/github/stars/Lightning-AI/litgpt?style=social&color=white)](https://github.com/Lightning-AI/litgpt/stargazers)  
  Hackable, self-contained collection of 20+ open-weight LLM architectures with clean PyTorch Lightning recipes for pre-training, LoRA/Adapter fine-tuning, and quantization.

- **[Axolotl](https://github.com/axolotl-ai-cloud/axolotl)** [![GitHub_Stars](https://img.shields.io/github/stars/axolotl-ai-cloud/axolotl?style=social&color=white)](https://github.com/axolotl-ai-cloud/axolotl/stargazers)  
  YAML-driven post-training harness streamlining multi-GPU fine-tuning, sequence packing, FlashAttention-2/3, QLoRA, DPO, and GRPO across Hugging Face architectures.

- **[SkyPilot](https://github.com/skypilot-org/skypilot)** [![GitHub_Stars](https://img.shields.io/github/stars/skypilot-org/skypilot?style=social&color=white)](https://github.com/skypilot-org/skypilot/stargazers)  
  Cloud-agnostic ML infrastructure broker that automatically provisions the cheapest available GPUs across AWS, GCP, Azure, Lambda, and RunPod for spot-resilient training jobs.

- **[OpenRLHF](https://github.com/OpenRLHF/OpenRLHF)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenRLHF/OpenRLHF?style=social&color=white)](https://github.com/OpenRLHF/OpenRLHF/stargazers)  
  High-performance open-source RLHF framework built on Ray, vLLM, and DeepSpeed supporting scalable PPO, DPO, GRPO, and iterative reward-model training.

- **[bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes)** [![GitHub_Stars](https://img.shields.io/github/stars/bitsandbytes-foundation/bitsandbytes?style=social&color=white)](https://github.com/bitsandbytes-foundation/bitsandbytes/stargazers)  
  Lightweight Python wrapper around custom CUDA/ROCm kernels enabling 8-bit and 4-bit NormalFloat (`NF4`) quantization and paged optimizers essential for QLoRA fine-tuning.

- **[MergeKit](https://github.com/arcee-ai/mergekit)** [![GitHub_Stars](https://img.shields.io/github/stars/arcee-ai/mergekit?style=social&color=white)](https://github.com/arcee-ai/mergekit/stargazers)  
  Toolkit for merging pre-trained and fine-tuned language models using SLERP, TIES, DARE, and frankenmerging techniques without additional GPU training compute.

- **[Liger-Kernel (LinkedIn)](https://github.com/linkedin/Liger-Kernel)** [![GitHub_Stars](https://img.shields.io/github/stars/linkedin/Liger-Kernel?style=social&color=white)](https://github.com/linkedin/Liger-Kernel/stargazers)  
  Collection of fused Triton kernels for LLM training (RMSNorm, RoPE, SwiGLU, CrossEntropy) that boost throughput and cut peak GPU memory.

- **[TorchTitan (PyTorch)](https://github.com/pytorch/torchtitan)** [![GitHub_Stars](https://img.shields.io/github/stars/pytorch/torchtitan?style=social&color=white)](https://github.com/pytorch/torchtitan/stargazers)  
  PyTorch-native platform for large-scale generative AI pre-training demonstrating clean 4D parallelism (`FSDP2`, Tensor Parallel, Pipeline Parallel, Context Parallel) and Float8 training.

- **[torchtune (PyTorch Native)](https://github.com/pytorch/torchtune)** [![GitHub_Stars](https://img.shields.io/github/stars/pytorch/torchtune?style=social&color=white)](https://github.com/pytorch/torchtune/stargazers)  
  Official PyTorch-native library offering clean, hackable, memory-efficient recipes for fine-tuning, quantizing (QAT), and post-training Llama, Qwen, Gemma, and Mistral models.

- **[Argilla](https://github.com/argilla-io/argilla)** [![GitHub_Stars](https://img.shields.io/github/stars/argilla-io/argilla?style=social&color=white)](https://github.com/argilla-io/argilla/stargazers)  
  Collaboration platform for human-in-the-loop dataset curation, preference annotation, and prompt/response quality auditing before SFT/DPO training.

- **[LLM Foundry (MosaicML)](https://github.com/mosaicml/llm-foundry)** [![GitHub_Stars](https://img.shields.io/github/stars/mosaicml/llm-foundry?style=social&color=white)](https://github.com/mosaicml/llm-foundry/stargazers)  
  Production-grade codebase for pre-training, fine-tuning, and evaluating MPT and Llama-family LLMs on multi-node GPU clusters with Composer and FSDP.

- **[Distilabel (Argilla)](https://github.com/argilla-io/distilabel)** [![GitHub_Stars](https://img.shields.io/github/stars/argilla-io/distilabel?style=social&color=white)](https://github.com/argilla-io/distilabel/stargazers)  
  Open-source framework for synthetic data generation and AI feedback pipelines, building high-quality SFT instruction datasets and DPO preference pairs using teacher LLMs.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Custom-LLM-Fine-Tuning-Training&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Custom-LLM-Fine-Tuning-Training&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Custom LLM Fine-Tuning & Training**! 🙏

If you found this curated list helpful:
- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize or contribute new tools
- 📢 **Share** it with your ML engineering and AI research community
- ☕ **Buy me a coffee / Sponsor** on the [GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)
