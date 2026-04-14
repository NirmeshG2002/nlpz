Multi-label Toxicity Classification: Hybrid GRU-Attention Architecture
This repository is a technical showcase of a deep learning approach to multi-label text classification, specifically designed to navigate the challenges of severe class imbalance and semantic nuance in toxic comment datasets.

Project Overview
The objective was to build a robust NLP pipeline capable of identifying multiple overlapping categories of toxicity (e.g., toxic, severe toxic, obscene, threat, insult, identity hate). The solution bridges the gap between traditional recurrent architectures and modern attention mechanisms to capture both sequential context and global importance.

Architecture Highlights
The model utilizes a custom hybrid architecture implemented in TensorFlow/Keras:

Dual-Stream Embedding: Leveraging pre-trained embeddings with spatial dropout for robust feature representation.

Bidirectional GRU Backbone: Captures long-range dependencies and sequential context from text.

Custom Multi-Head Attention (MHA): Implemented a self-attention layer with LayerNormalization to weigh the importance of specific tokens across the sequence, regardless of their distance.

Meta-Learner MLP: A dense bottleneck layer that aggregates features from the attention and recurrent streams to produce final multi-label probabilities.

Engineering Challenges & Solutions
Class Imbalance: Navigated extreme data skewness using targeted data augmentation and weighted loss functions to ensure minority classes (like "threat") were not overshadowed by majority "neutral" samples.

Interpretability: Integrated SHAP (SHapley Additive exPlanations) analysis to validate model decisions, ensuring the attention heads were focusing on relevant linguistic markers rather than noise.

Performance: Achieved a significant lift in Macro F1-score (+12%) over baseline GRU models through iterative architecture tuning.

[Note on Execution]
This repository is maintained as a static architectural review. Due to the high-compute requirements for training and the massive scale of the underlying datasets (e.g., Jigsaw Toxicity), this project is not intended for local reproduction. It serves as a portfolio of custom layer implementation and NLP pipeline design.