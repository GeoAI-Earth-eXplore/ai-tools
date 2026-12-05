# AI Tools

A curated collection of artificial intelligence, machine learning, deep learning, model interpretation, model deployment, and GPU computing tools relevant to GeoAI, remote sensing, and geospatial applications.

The goal of this repository is to make useful AI tools easier to discover and compare across model development, training, evaluation, interpretation, acceleration, and deployment workflows.

## Categories

- [Deep Learning Frameworks and Libraries](#deep-learning-frameworks-and-libraries)
- [Segmentation and Computer Vision](#segmentation-and-computer-vision)
- [Machine Learning](#machine-learning)
- [Automated Machine Learning](#automated-machine-learning)
- [Anomaly Detection](#anomaly-detection)
- [Time Series and Forecasting](#time-series-and-forecasting)
- [Model Interpretation and Explainability](#model-interpretation-and-explainability)
- [Image Evaluation and Similarity](#image-evaluation-and-similarity)
- [Large Language and Vision-Language Models](#large-language-and-vision-language-models)
- [World Models and Physical AI](#world-models-and-physical-ai)
- [AI Platforms and Developer Tools](#ai-platforms-and-developer-tools)
- [MLOps, CI/CD, and Workflow Automation](#mlops-cicd-and-workflow-automation)
- [Model Deployment and Inference](#model-deployment-and-inference)
- [GPU and Accelerated Computing](#gpu-and-accelerated-computing)

---

## Deep Learning Frameworks and Libraries

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [PyTorch](https://pytorch.org/) | Open-source deep learning framework widely used for computer vision, remote sensing, and GeoAI model development. | PyTorch Foundation | Deep learning | Open source |
| [TorchGeo](https://github.com/torchgeo/torchgeo) | PyTorch domain library providing geospatial datasets, samplers, transforms, and pretrained models for machine learning with spatial and remote sensing data. | TorchGeo | GeoAI / remote sensing | Open source |
| [segmentation_models.pytorch](https://github.com/qubvel-org/segmentation_models.pytorch) | PyTorch library providing semantic segmentation architectures, encoders, losses, and utilities. | Community project | Semantic segmentation | Open source |

---

## Segmentation and Computer Vision

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [segmentation_models.pytorch](https://github.com/qubvel-org/segmentation_models.pytorch) | Collection of segmentation architectures and pretrained encoders for image segmentation tasks. | Community project | Semantic segmentation | Open source |
| [Urban Tree Detection](https://github.com/jonathanventura/urban-tree-detection) | Tree detection workflow that can support object detection and annotation in aerial imagery. | Research project | Object detection / trees | Open source |
| [CanopyRS](https://github.com/hugobaudchon/CanopyRS) | Remote sensing framework and resources for canopy and tree-related deep learning workflows. | Research project | Tree crowns / canopy mapping | Open source |
| [SAM 1](https://github.com/facebookresearch/segment-anything) | Original Segment Anything Model for promptable image segmentation with strong zero-shot transfer capabilities. | Meta | Image segmentation / promptable vision | Open source |
| [SAM 2](https://ai.meta.com/research/sam2/) | Unified model for segmenting and tracking objects across images and videos using click, box, or mask prompts. | Meta | Image and video segmentation / tracking | Open model / research |
| [SAM 3](https://ai.meta.com/research/sam3/) | Unified model for detecting, segmenting, and tracking visual concepts using text, exemplar, and visual prompts. | Meta | Detection / segmentation / tracking | Open model / research |
| [SAM 3.1](https://ai.meta.com/blog/segment-anything-model-3/) | Updated SAM 3 release with improved inference efficiency, new checkpoints, and faster multi-object video tracking through Object Multiplex. | Meta | Detection / segmentation / multi-object tracking | Open model / research |
| [SAM 3D](https://ai.meta.com/research/sam3d/) | 3D reconstruction and spatial understanding models for people, objects, and scenes, with potential relevance to future GeoAI and LiDAR workflows. | Meta | 3D reconstruction / spatial vision | Research |
| [RF-DETR](https://github.com/roboflow/rf-detr) | Real-time transformer architecture for object detection and instance segmentation using a DINOv2 vision transformer backbone. | Roboflow | Object detection / instance segmentation | Open source / mixed model licensing |
| [TOFMapper](https://github.com/Moerizzy/TOFMapper) | Semantic segmentation tool for mapping and classifying trees outside forests in high-resolution aerial imagery, including forest, patch, linear, and individual-tree classes. | Moritz Lucas et al. | Tree segmentation / aerial imagery | Open source |
| [FSVLM](https://github.com/WithoutOcean/FSVLM-A-Vision-Language-Model-for-Remote-Sensing-Farmland-Segmentation) | Vision-language model designed for farmland segmentation in remote sensing imagery. | Research project | Farmland segmentation / vision-language learning | Open source / research |

---

## Machine Learning

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [XGBoost](https://xgboost.ai/) | Optimized gradient boosting library widely used for classification, regression, ranking, and tabular machine learning. | XGBoost Project | Gradient boosting | Open source |
| [LightGBM](https://lightgbm.readthedocs.io/en/stable/) | Gradient boosting framework designed for efficient and scalable machine learning. | Microsoft / community | Gradient boosting | Open source |
| [scikit-learn](https://scikit-learn.org/) | General-purpose machine learning library providing classification, regression, clustering, preprocessing, and model evaluation tools. | scikit-learn | Machine learning | Open source |
| [Google Decision Forests](https://developers.google.com/machine-learning/decision-forests) | Documentation and tools for decision tree and forest-based machine learning methods. | Google | Tree-based machine learning | Open documentation / tools |
| [SoilNet](https://github.com/moienr/SoilNet) | Spatiotemporal and self-supervised deep-learning framework for large-scale soil-property and soil organic carbon prediction. | Research project | Digital soil mapping / soil prediction | Open source / research |

---

## Automated Machine Learning

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [AutoGluon](https://auto.gluon.ai/stable/cheatsheet.html) | Automated machine learning framework for building models across tabular, multimodal, time-series, and other prediction tasks. | AWS / community | AutoML | Open source |

---

## Anomaly Detection

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [Anomalib](https://anomalib.readthedocs.io/en/latest/markdown/get_started/anomalib.html) | Deep learning library for visual anomaly detection with multiple algorithms, datasets, training workflows, and deployment utilities. | OpenVINO / community | Visual anomaly detection | Open source |
| [GANomaly](https://github.com/samet-akcay/ganomaly) | GAN-based anomaly detection implementation for identifying abnormal visual samples. | Research project | Anomaly detection / GAN | Open source |

---

## Time Series and Forecasting

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [NeuralForecast](https://nixtlaverse.nixtla.io/neuralforecast/docs/getting-started/introduction.html) | Neural forecasting library providing deep learning models for time-series prediction and forecasting workflows. | Nixtla | Time series / forecasting | Open source |

---

## Model Interpretation and Explainability

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [Partial Dependence](https://scikit-learn.org/stable/modules/partial_dependence.html) | Tools for visualizing how model predictions change with respect to one or more input features. | scikit-learn | Model interpretation | Open source |
| [Permutation Importance](https://scikit-learn.org/stable/modules/permutation_importance.html) | Model-agnostic method for estimating feature importance by measuring changes in model performance after feature permutation. | scikit-learn | Feature importance | Open source |
| [Variable Importances](https://developers.google.com/machine-learning/decision-forests/variable-importances) | Documentation covering several feature-importance measures used in decision forest models. | Google | Feature importance | Open documentation |
| [SHAP](https://christophm.github.io/interpretable-ml-book/shap.html) | Framework based on Shapley values for explaining individual and global machine learning predictions. | Interpretable Machine Learning | Explainable AI | Open |

A useful distinction is that partial dependence primarily describes the shape of a model's response to a feature, while permutation importance and other importance measures are more appropriate when evaluating a feature's contribution to predictive performance.

---

## Image Evaluation and Similarity

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [Image Similarity Measures](https://github.com/nekhtiari/image-similarity-measures) | Python implementations of image-quality and similarity metrics for comparing reconstructed, enhanced, or generated imagery. | Community project | Image evaluation | Open source |

---

## Large Language and Vision-Language Models

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [Ministral 3 14B Reasoning 2512](https://huggingface.co/mistralai/Ministral-3-14B-Reasoning-2512) | Multimodal reasoning model with vision support, long-context reasoning, native function calling, structured JSON output, and edge-oriented deployment capabilities. | Mistral AI | Vision-language reasoning / agentic AI / local deployment | Apache 2.0 |

---

## World Models and Physical AI

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [NVIDIA Cosmos](https://github.com/nvidia/cosmos) | Open platform of world foundation models, datasets, and tools for physical AI applications including robotics, autonomous systems, smart infrastructure, and agriculture. | NVIDIA | World models / physical AI / multimodal reasoning | Open models / platform |

---

## AI Platforms and Developer Tools

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [Google AI for Developers](https://ai.google.dev/) | Developer platform providing access to Google AI models, APIs, SDKs, documentation, and development tools. | Google | AI development platform | Platform access |
| [Nyckel](https://www.nyckel.com/) | Managed machine learning platform for building image, text, and classification workflows through APIs and hosted training tools. | Nyckel | Managed machine learning | Commercial / platform access |
| [Cloudflare AI](https://developers.cloudflare.com/ai/) | AI development platform providing Workers AI, AI Gateway, Vectorize, AI Search, agent infrastructure, and related services for building and deploying AI applications. | Cloudflare | AI development / inference / deployment | Platform access |
| [NVIDIA NeMo](https://www.nvidia.com/en-us/ai-data-science/products/nemo/) | End-to-end platform for building, customizing, evaluating, governing, and deploying generative AI models and agentic systems. | NVIDIA | Generative AI / agents / model customization / deployment | Platform access |

---

## MLOps, CI/CD, and Workflow Automation

Tools for automating machine-learning development, testing, training, experiment tracking, pipelines, deployment, and reproducible ML workflows.

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [GitHub Actions](https://github.com/features/actions) | CI/CD and workflow automation platform integrated with GitHub for automated testing, builds, training workflows, and deployment. | GitHub | CI/CD / workflow automation | Free / commercial |
| [GitLab CI/CD](https://docs.gitlab.com/ci/) | Integrated CI/CD system for automating testing, model training, software builds, and deployment pipelines. | GitLab | CI/CD / workflow automation | Open source / commercial |
| [Jenkins](https://www.jenkins.io/) | Extensible automation server for building customizable CI/CD, testing, training, and deployment pipelines. | Jenkins Project | CI/CD / automation | Open source |
| [Azure Pipelines](https://azure.microsoft.com/en-us/products/devops/pipelines) | Cloud CI/CD service for automating builds, tests, and deployments across software and machine-learning workflows. | Microsoft | CI/CD / cloud automation | Free tier / commercial |
| [Azure Machine Learning](https://azure.microsoft.com/en-us/products/machine-learning) | Managed cloud platform for machine-learning development, training, experiment management, deployment, and monitoring. | Microsoft | MLOps / model training / deployment | Commercial / cloud access |
| [MLflow](https://mlflow.org/) | Open-source platform for tracking machine-learning experiments, managing models, packaging workflows, and supporting model lifecycle management. | MLflow Project | Experiment tracking / MLOps | Open source |
| [Kubeflow Pipelines](https://www.kubeflow.org/docs/components/pipelines/) | Kubernetes-based system for defining, orchestrating, and reproducibly executing machine-learning workflows and pipelines. | Kubeflow | ML pipelines / orchestration | Open source |

---

## Model Deployment and Inference

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [ONNX Runtime](https://onnxruntime.ai/) | Cross-platform inference engine for deploying and accelerating machine learning models exported in ONNX format. | Microsoft | Model inference / deployment | Open source |

---

## GPU and Accelerated Computing

| Resource | Description | Organization | Focus | Access |
|---|---|---|---|---|
| [RAPIDS](https://rapids.ai/) | GPU-accelerated ecosystem for data science and machine learning using NVIDIA GPUs. | NVIDIA | GPU data science | Open source |
| [cuDF](https://docs.rapids.ai/api/cudf/stable/) | GPU-accelerated dataframe library designed to provide pandas-like workflows on NVIDIA GPUs. | NVIDIA | GPU dataframes | Open source |
| [CuPy](https://cupy.dev/) | NumPy-compatible array library accelerated using NVIDIA CUDA GPUs. | Preferred Networks / community | GPU numerical computing | Open source |
| [cuml.accel](https://docs.rapids.ai/api/cuml/stable/zero-code-change/) | RAPIDS acceleration layer for running supported scikit-learn, UMAP, and HDBSCAN workflows on GPUs with minimal or no code changes. | NVIDIA RAPIDS | GPU machine learning | Open source |
| [RAPIDS cuDF and CuPy Guide](https://developer.nvidia.com/blog/10-minutes-to-data-science-transitioning-between-rapids-cudf-and-cupy-libraries/) | Practical guide for transitioning between RAPIDS cuDF and CuPy in GPU-accelerated data science workflows. | NVIDIA | GPU computing | Open |
| [Higgsfield](https://github.com/higgsfield-ai/higgsfield) | Fault-tolerant GPU orchestration and machine learning framework for distributed training of very large neural networks. | Higgsfield | Distributed training / GPU orchestration | Open source |

---
