# multimodal-pilot-continual-learning
# Catastrophic Forgetting-Resilient Multimodal Continual Learning Framework for Adaptive Pilot Cognitive State Assessment

A multimodal deep learning framework that combines EEG and GSR physiological signals with Mamba-inspired sequence modelling and replay-based continual learning to classify pilot cognitive states while reducing catastrophic forgetting.

##  Project Overview

Pilot cognitive conditions such as attention shifts, distraction, and sudden surprise can influence aviation safety. Traditional machine learning models are generally trained in static settings and may struggle to adapt when new pilot data becomes available, often resulting in catastrophic forgetting.

This project proposes a multimodal continual learning framework that processes Electroencephalogram (EEG) and Galvanic Skin Response (GSR) signals to assess pilot cognitive states.

The framework uses a Mamba-inspired deep learning architecture to capture temporal dependencies in physiological signals and an Experience Replay mechanism to retain previously learned knowledge while adapting to new pilots.

##  Objectives

- Analyze EEG and GSR signals for pilot cognitive state assessment.
- Develop a Mamba-inspired deep learning architecture for temporal feature learning.
- Implement replay-based continual learning to reduce catastrophic forgetting.
- Evaluate model performance across sequential pilot-specific tasks.
- Assess generalization on previously unseen pilot data.

##  Methodology

The proposed framework consists of the following stages:

1. **Data Acquisition:** Physiological signals are obtained from the NASA Flight Crew Physiological Data for Crew State Monitoring dataset.

2. **Signal Preprocessing:** Missing values are handled using interpolation and forward/backward filling. EEG signals undergo band-pass filtering, while GSR signals undergo baseline correction.

3. **Multimodal Fusion:** EEG and GSR signals are combined using early fusion to create a unified physiological representation.

4. **Normalization and Windowing:** Z-score normalization and overlapping sliding windows are applied to prepare sequential inputs.

5. **Mamba-Inspired Architecture:** A deep learning model is developed to learn temporal patterns from multimodal physiological signals.

6. **Continual Learning:** Experience Replay maintains a memory buffer containing representative samples from previously learned pilot tasks. Current and replayed samples are combined during sequential training to reduce catastrophic forgetting.

7. **Evaluation:** The framework is evaluated using classification metrics and continual learning measures, including average accuracy, forgetting, backward transfer (BWT), and forward transfer (FWT).

##  Cognitive State Classification

The framework focuses on three pilot cognitive states:

- **CA:** Channelized Attention
- **DA:** Diverted Attention
- **SS:** Startle/Surprise

##  Experimental Results

The proposed replay-based continual learning framework achieved the following results in the reported experiments:

| Evaluation Metric | Result |
|---|---:|
| Average Accuracy | 87.83% |
| Average Forgetting | 0.0633 |
| Backward Transfer (BWT) | -0.0633 |
| Forward Transfer (FWT) | 0.0000 |

The results indicate relatively stable performance across sequential learning tasks, with limited forgetting of previously acquired knowledge.

The evaluation also includes task-wise accuracy analysis, class-wise F1-scores, confusion matrices, and performance visualizations.

##  Technologies Used

- **Programming Language:** Python
- **Deep Learning:** PyTorch
- **Data Processing:** NumPy, Pandas
- **Machine Learning:** Scikit-learn
- **Data Visualization:** Matplotlib, Seaborn
- **Development Environment:** Google Colab, Jupyter Notebook

##  Repository Structure

```text
multimodal-pilot-continual-learning/
│
├── pilot_cognitive_state_continual_learning.ipynb
│   └── Main implementation and experiments
│
├── README.md
│   └── Project documentation
│
└── .gitignore
```

##  How to Run

The implementation is provided as a Google Colab-compatible Jupyter Notebook.

1. Clone or download this repository.
2. Open `pilot_cognitive_state_continual_learning.ipynb` using Google Colab.
3. Obtain the required NASA physiological dataset files through the appropriate dataset source and permissions.
4. Upload or mount the dataset files in Google Colab.
5. Update the dataset paths in the notebook if necessary.
6. Execute the notebook cells sequentially to perform preprocessing, model training, continual learning, and evaluation.

**Note:** The dataset files are not included in this repository. The notebook requires the corresponding data files to execute the experiments.

## Project Team

This was a collaborative academic project completed as part of the Bachelor of Technology in Computer Science and Engineering.

- MD. Sahera
- Suhana Parveen Shaik
- P. Naga Ramarao

**Project Guide:** Mrs. Ch. Raga Madhuri, Assistant Professor, Department of Computer Science and Engineering.

**Institution:** Velagapudi Ramakrishna Siddhartha Engineering College, Vijayawada, India.

**Academic Year:** 2025–2026

##  Research Significance

This project explores the integration of multimodal physiological signal processing, deep learning, and continual learning for adaptive pilot cognitive state assessment. The use of replay-based learning addresses the challenge of catastrophic forgetting when adapting models to sequentially arriving pilot data.

Future extensions may explore more advanced continual learning strategies, improved multimodal fusion mechanisms, and real-time pilot cognitive monitoring.

---

**Keywords:** EEG, GSR, Mamba, Continual Learning, Experience Replay, Catastrophic Forgetting, Deep Learning, Pilot Cognitive State Assessment.
