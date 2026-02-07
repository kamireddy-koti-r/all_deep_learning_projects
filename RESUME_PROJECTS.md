# Deep Learning & AI Projects Portfolio

**Repository:** [https://github.com/kamireddy-koti-r/all_deep_learning_projects](https://github.com/kamireddy-koti-r/all_deep_learning_projects)

---

## Large Language Models (LLM) & Fine-Tuning

### Production-Ready LLaMA Fine-Tuning Pipeline
Engineered production-grade fine-tuning pipeline for LLaMA models using Unsloth and QLoRA with 4-bit quantization, achieving 3x faster training and 50% memory reduction through optimized PyTorch transformers. Implemented parameter-efficient fine-tuning (PEFT) with bitsandbytes for scalable inference optimization.  
**Technologies:** Unsloth, QLoRA, PyTorch, Transformers, bitsandbytes, 4-bit Quantization  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/FineTuning/Final_Prod_Finetuning_LLama_Unsloth.ipynb)

### LLM Instruction Fine-Tuning from Scratch
Built custom transformer architecture from scratch implementing multi-head attention, layer normalization, and causal masking for instruction-following tasks. Developed end-to-end training pipeline using PyTorch with custom attention mechanisms and positional encodings for enhanced instruction comprehension.  
**Technologies:** PyTorch, Transformers, Multi-Head Attention, Layer Normalization, Causal Masking  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/LLM/LLM_Instruction_Fine_tuning.ipynb)

### LLM-Based Text Classification System
Developed text classification system fine-tuning pre-trained language models for SMS spam detection on UCI ML dataset. Implemented transfer learning strategy leveraging transformer architectures with custom data preprocessing pipelines, achieving high accuracy in binary classification tasks.  
**Technologies:** PyTorch, Transformers, Transfer Learning, NLP, Text Classification  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/LLM/LLM_Classification_finetuning.ipynb)

### Large Language Model Pre-Training from Scratch
Architected and pre-trained a large language model from ground-up implementing tokenization with tiktoken, custom embedding layers, and full transformer architecture. Built complete training loop on "the-verdict" text corpus with position-aware attention mechanisms and gradient optimization.  
**Technologies:** PyTorch, Tiktoken, Transformer Architecture, Custom Embeddings, Training from Scratch  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/LLM/Pretraining_LLM_From_Scratch_Final.ipynb)

### Small Language Model (50-60M Parameters)
Designed and trained 50-60M parameter Small Language Model from scratch on TinyStories dataset (GPT-3.5/4 generated synthetic stories). Implemented custom tokenization, transformer blocks, and training optimization for creative text generation with coherent narrative structures from limited vocabularies.  
**Technologies:** PyTorch, HuggingFace Datasets, Transformers, TinyStories Dataset, Text Generation  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/LLM/Small_Language_Model_Scratch_Final.ipynb)

---

## Generative AI & Image Synthesis

### GAN-Based Synthetic Face Generation
Developed Generative Adversarial Network (GAN) for realistic face synthesis using 23.3GB Face Mask Lite Dataset from Kaggle. Implemented generator-discriminator architecture with PyTorch and torchvision for high-quality synthetic face generation with adversarial training optimization.  
**Technologies:** PyTorch, GANs, Torchvision, Adversarial Training, Image Synthesis  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/ImageGeneration/Generating_fake_faces_using_GAN.ipynb)

### Diffusion Model Fine-Tuning & Guidance System
Built controlled image generation system fine-tuning diffusion models with custom guidance mechanisms and faster sampling schedulers. Integrated HuggingFace Diffusers with Weights & Biases tracking, implementing inference-time guidance and accelerated training with open-clip-torch embeddings.  
**Technologies:** Diffusers, Accelerate, WandB, Open-CLIP, Sampling Schedulers, Fine-Tuning  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/ImageGeneration/DiffusionModels_finetuning_and_guidance.ipynb)

### Stable Diffusion Multi-Modal Image Pipeline
Implemented comprehensive Stable Diffusion pipeline supporting text-to-image, image-to-image, inpainting, and depth-to-image generation. Developed custom sampling loops and pipeline components using VAE, UNet, and scheduler architectures for versatile image generation and editing workflows.  
**Technologies:** Stable Diffusion, Diffusers, VAE, UNet, Transformers, Multi-Modal Generation  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/ImageGeneration/Stable_diffusion_introduction.ipynb)

---

## Computer Vision Transformers

### Vision Transformer (ViT) Implementation from Scratch
Architected complete Vision Transformer from first principles implementing patch-based image processing with self-attention mechanisms. Built full transformer architecture using PyTorch and einops without external models, demonstrating deep understanding of attention-based vision architectures.  
**Technologies:** PyTorch, Einops, Self-Attention, Patch Embeddings, Transformer Architecture  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/Transformer%20for%20vision/Vision_Transformer_Coded_From_Scratch.ipynb)

### DeiT with Knowledge Distillation
Developed Data-Efficient Image Transformer (DeiT) with knowledge distillation from ResNet-50 teacher to ViT student on MNIST. Implemented 4-layer transformer with 4 attention heads and 16-dimensional embeddings, achieving efficient training with teacher-student learning paradigm.  
**Technologies:** PyTorch, Knowledge Distillation, DeiT, ResNet-50, Torchvision, MNIST  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/Transformer%20for%20vision/DEIT_from_scratch.ipynb)

### DETR Object Detection System (Image & Video)
Built end-to-end object detection system using Detection Transformer (DETR) with ResNet-50 backbone for both image and video processing. Implemented frame-by-frame video object detection pipeline leveraging transformer encoder-decoder architecture with HuggingFace pre-trained models.  
**Technologies:** DETR, Transformers, ResNet-50, Video Processing, Object Detection, PyTorch  
**GitHub:** [Image Detection](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/Transformer%20for%20vision/DETR_inference_on_image.ipynb) | [Video Detection](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/Transformer%20for%20vision/DETR_inference_on_video.ipynb)

### Vision-Language Model (VLM) from Scratch
Engineered custom Vision-Language Model from scratch for geometric shape recognition across 9 colors, 3 shapes, and 9 positions. Implemented contrastive learning with temperature scaling (0.07) on synthetic dataset using PyTorch and PIL for multi-modal understanding.  
**Technologies:** PyTorch, PIL, Contrastive Learning, Vision-Language Models, Synthetic Data  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/Transformer%20for%20vision/VLM_from_scratch_for_geometry_shapes.ipynb)

### TimeSformer for Video Understanding
Implemented TimeSformer temporal transformer architecture for video classification and understanding. Leveraged einops, timm pre-trained backbones, and torchvision for spatiotemporal feature extraction with efficient video processing pipelines.  
**Technologies:** TimeSformer, Einops, TIMM, Torchvision, Video Classification, PyTorch  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/Transformer%20for%20vision/TimeSformer.ipynb)

### Variational Autoencoder (VAE) for Image Generation
Designed Variational Autoencoder for unsupervised image reconstruction and generation on MNIST and FashionMNIST datasets. Implemented probabilistic encoder-decoder architecture with reparameterization trick for learning latent space representations and generative modeling.  
**Technologies:** PyTorch, VAE, Torchvision, Latent Space, Unsupervised Learning, MNIST  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/Transformer%20for%20vision/Variational_Auto_Encoder_for_MNIST_fashionMNIST.ipynb)

### Flamingo Vision-Language Inference
Deployed Flamingo multi-modal LLM for image understanding and captioning leveraging pre-trained vision-language models. Integrated HuggingFace Transformers with open-clip-torch for zero-shot image-text reasoning and visual question answering capabilities.  
**Technologies:** Flamingo, Transformers, Open-CLIP, Multi-Modal LLM, Vision-Language Models  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/Transformer%20for%20vision/Flamingo_inference.ipynb)

---

## Natural Language Processing & Topic Modeling

### GPU-Accelerated Topic Modeling with Quantized LLMs
Developed scalable topic modeling system for ArXiv abstracts using quantized LLMs with BERTopic and NVIDIA RAPIDS (cuML). Implemented HDBSCAN clustering, UMAP dimensionalization, and llama-cpp-python for efficient topic extraction with DataMapPlot visualization, leveraging GPU acceleration for large-scale document analysis.  
**Technologies:** BERTopic, Llama-cpp-python, cuML, HDBSCAN, UMAP, RAPIDS, Quantization  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/Text_Classification_and_Topic_Modelling/Topic_Modeling_with_Quantized_LLMs.ipynb)

### Hybrid Text Classification with LLMs
Built text classification system combining representative (BERT embeddings) and generative (GPT) models for zero-shot and fine-tuned approaches. Integrated sentence-transformers and OpenAI API with HuggingFace datasets for flexible classification strategies across diverse NLP tasks.  
**Technologies:** BERT, GPT, Transformers, Sentence-Transformers, OpenAI API, Zero-Shot Learning  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/Text_Classification_and_Topic_Modelling/Text_Classification_using_LLMs.ipynb)

---

## Reinforcement Learning & LLM Alignment

### RLHF with Proximal Policy Optimization (PPO)
Implemented Reinforcement Learning from Human Feedback pipeline using OpenRLHF framework with Proximal Policy Optimization algorithm. Conducted comprehensive code analysis and tutorial development for LLM alignment with human preferences through policy gradient optimization.  
**Technologies:** OpenRLHF, PPO, RLHF, Policy Optimization, LLM Alignment, Reinforcement Learning  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/RL/OpenRLHF_PPO_Tutorial_and_Code_Analysis.ipynb)

### Reward Model Training for RLHF
Designed reward model training pipeline for RLHF using OpenRLHF framework with supervised learning on human preference data. Implemented preference modeling system for accurate reward prediction enabling effective LLM alignment and behavioral optimization.  
**Technologies:** OpenRLHF, Reward Modeling, Preference Learning, RLHF, Supervised Learning  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/RL/OpenRLHF_Reward_Model_Training_and_Code_Analysis.ipynb)

---

## Autonomous AI Agents & Systems

### End-to-End Travel Planning Agent with LangGraph
Architected autonomous travel planning agent using LangGraph with Streamlit web interface, SerpAPI web search integration, and SendGrid email automation. Deployed production-ready system on Google Colab with public URL tunneling, integrating OpenAI models for intelligent itinerary generation and booking workflows.  
**Technologies:** LangGraph, Streamlit, SerpAPI, SendGrid, OpenAI, Colab Deployment, Web Automation  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/Agents/End_to_End_Travel_Agent_using_Langgraph.ipynb)

### Multi-Agent System Evaluation with Portkey AI Gateway
Built comprehensive monitoring and evaluation framework for CrewAI multi-agent systems using Portkey AI Gateway. Implemented cost analysis, token usage tracking, and latency monitoring across GPT-4o and Claude-3.5-Sonnet models for role-playing autonomous agent systems.  
**Technologies:** CrewAI, Portkey AI Gateway, GPT-4o, Claude-3.5-Sonnet, Multi-Agent Systems  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/Agents/Evaluating_CrewAI_Agents_using_PortKey.ipynb)

### Job Application Optimization Multi-Agent System
Developed intelligent job application booster using CrewAI framework with 5-stage pipeline: job analysis, skill matching, resume reshaping, language optimization, and interview preparation. Implemented collaborative agent system with crewai_tools for automated career development and application enhancement workflows.  
**Technologies:** CrewAI, Multi-Agent Systems, crewai_tools, NLP, Resume Optimization, Python 3.10+  
**GitHub:** [View Project](https://github.com/kamireddy-koti-r/all_deep_learning_projects/blob/main/Agents/Job_Application_Booster_using_CrewAI.ipynb)

---

## Technical Skills Summary

**Deep Learning Frameworks:** PyTorch, TensorFlow, HuggingFace Transformers, Diffusers  
**LLM Technologies:** Fine-Tuning (QLoRA, PEFT), Quantization, RLHF, Instruction Tuning  
**Computer Vision:** Vision Transformers, Object Detection (DETR), GANs, Diffusion Models, VAE  
**NLP & Text:** BERT, GPT, Topic Modeling, Text Classification, Sentence Transformers  
**AI Agents:** LangGraph, CrewAI, Multi-Agent Systems, Autonomous Workflows  
**Optimization:** 4-bit Quantization, Knowledge Distillation, GPU Acceleration (RAPIDS), PEFT  
**MLOps:** Weights & Biases, Portkey AI Gateway, Model Deployment, Streamlit  
**Libraries:** einops, timm, UMAP, HDBSCAN, BERTopic, Open-CLIP, SerpAPI, SendGrid

---

**Total Projects:** 23 comprehensive deep learning implementations spanning LLM development, generative AI, computer vision, NLP, reinforcement learning, and autonomous agent systems.

**Note:** All projects include complete implementation code with detailed documentation and reproducible results. Each notebook demonstrates hands-on expertise with cutting-edge AI/ML technologies and production-ready development practices.
