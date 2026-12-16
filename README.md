# 🎙️ Enhancing Automatic Pronunciation Assessment: From Speaker Embeddings to GOP-based Multi-Level Analysis

> **A research-driven study on Automatic Pronunciation Assessment (APA), speaker representation learning, and Goodness of Pronunciation (GOP), with experiments conducted on SpeechOcean762, TIMIT, and L2-ARCTIC.**

---

# 📖 Overview

Automatic Pronunciation Assessment (APA) is an important component of **Computer Assisted Language Learning (CALL)** systems. Traditional systems rely heavily on acoustic models and **Goodness of Pronunciation (GOP)** scores, while recent research has shifted towards **Self-Supervised Learning (SSL)** based speech representations.

This repository documents my research journey—from studying classical speaker embedding techniques to understanding modern self-supervised speech representations, implementing a **GOP-based pronunciation assessment framework**, and exploring **phonological vector extraction using pretrained speech models**.

The research involves experiments on three speech datasets:

- **SpeechOcean762:** GOP-based pronunciation assessment and hierarchical feature engineering.
- **TIMIT:** Implementation of the Phonological Vectors research paper using pretrained speech representations.
- **L2-ARCTIC:** Extending the phonological vector extraction methodology to non-native English speech.

Rather than being a single implementation, this project represents an exploration of **how speech representation learning and pronunciation assessment have evolved**, and identifies promising directions for future research.

---

# 🚀 Research Journey

# **Phase I — Understanding Speaker Representation Learning**

Before beginning pronunciation assessment, I first studied the complete evolution of **speaker representation learning**, starting from classical statistical models to modern deep learning architectures.

## 🔹 Joint Factor Analysis (JFA)

### Topics Studied

* Session Variability
* Speaker Variability
* Factor Decomposition
* Eigenvoice and Eigenchannel Modeling

### Understanding Gained

* Why early speaker verification systems required separate modeling of speaker and channel variability.
* How JFA decomposes speech variability into independent latent factors.
* Limitations of handling large-scale speaker datasets due to separate variability modeling.

---

## 🔹 i-Vectors

### Topics Studied

* Universal Background Model (UBM)
* Baum-Welch Statistics
* Total Variability Space
* Total Variability Matrix (T-Matrix)
* PLDA Scoring
* Score Normalization

### Key Understanding

* Variable-length utterances can be represented using fixed-dimensional embeddings.
* Speaker and channel information are jointly modeled in the Total Variability Space.
* i-vectors became the foundation of modern speaker verification systems.

### Limitations

* Linear representation learning.
* Requires handcrafted acoustic features (MFCCs).
* Sensitive to channel variability.
* Multi-stage training pipeline.

---

## 🔹 x-Vectors

### Topics Studied

* Time Delay Neural Networks (TDNN)
* Context Expansion
* Statistics Pooling
* Segment-Level Embeddings
* Speaker Classification

### Key Learning

* Deep neural networks outperform statistical factor analysis.
* Speaker embeddings are learned directly from speaker identities.
* Statistics pooling enables fixed-dimensional representations from variable-length utterances.

---

## 🔹 ECAPA-TDNN

### Topics Studied

* Res2Net Blocks
* SE-Res2Blocks
* Multi-layer Feature Aggregation (MFA)
* Attentive Statistics Pooling
* Additive Angular Margin Softmax (AAM-Softmax)

### Key Findings

* Better channel attention mechanisms.
* Multi-scale temporal feature extraction.
* Improved speaker discrimination.
* Robust embeddings for noisy environments.
* Current state-of-the-art speaker verification architecture.

---

## 🔹 R-Vectors

### Topics Studied

* Room embeddings
* Acoustic environment representation
* Reverberation modeling
* Room classification using TDNN

### Understanding

* Speaker embedding architectures can also learn environmental characteristics.
* Robust feature learning beyond speaker identity.
* Improved handling of acoustic variability caused by room reverberation.

---

# **Phase II — Literature Survey on Pronunciation Assessment**

The primary research paper studied was:

> **GoP2Vec: Global and Local Context-Aware Goodness of Pronunciation Embedding for Pronunciation Assessment**

## 📚 Main Concepts Studied

* Traditional Goodness of Pronunciation (GOP)
* Limitations of GOP
* GoP2Vec Architecture
* Global Context Modeling
* Local Context Modeling
* Pronunciation Embeddings
* Bi-LSTM Context Modeling
* Speaker Embeddings (i-vectors)
* Data Augmentation
* Pronunciation Regression Network

## 💡 Key Understanding from GoP2Vec

Traditional GOP evaluates pronunciation independently for each phoneme.

However, human pronunciation assessment depends on much richer contextual information, including:

* Neighbouring phonemes
* Word context
* Sentence context
* Speaking fluency
* Co-articulation
* Prosody

GoP2Vec addresses these limitations by learning **context-aware pronunciation embeddings** instead of relying solely on raw GOP values.

---

# ⚠️ Limitations of GoP2Vec

While GoP2Vec significantly improves traditional GOP-based pronunciation assessment by incorporating contextual pronunciation embeddings, the literature review revealed several important limitations that motivated the next phase of this research.

## 1. Speaker Information Leakage

GoP2Vec incorporates **i-vector speaker embeddings** to provide additional acoustic information.

However, i-vectors encode not only pronunciation characteristics but also:

* Speaker identity
* Accent
* Gender
* Recording conditions
* Speaking style

As a result, the model may partially learn **who is speaking rather than how well the pronunciation is produced**, reducing its ability to generalize across unseen speakers.

## 2. Dependence on GOP Accuracy

The quality of GoP2Vec embeddings is directly dependent on the quality of the underlying **Goodness of Pronunciation (GOP)** scores.

Since GOP computation relies on Automatic Speech Recognition (ASR), errors in

* phoneme alignment,
* boundary detection,
* acoustic modeling, or
* accent mismatch

can propagate into the learned pronunciation embeddings, ultimately degrading pronunciation assessment performance.

## 3. Artificial Data Augmentation Effects

To improve model robustness, GoP2Vec employs augmentation techniques such as

* Time stretching
* Pitch scaling
* Speed perturbation

Although beneficial for increasing training data, these transformations may unintentionally alter

* phoneme duration,
* lexical stress,
* speaking rhythm,
* prosodic patterns,

producing unrealistic pronunciation characteristics that are not representative of natural speech.

## 4. Limited Generalization

GoP2Vec is trained on relatively small annotated pronunciation datasets.

Consequently, the model is susceptible to overfitting, learning speaker-specific or dataset-specific characteristics instead of developing pronunciation representations that generalize well across speakers, accents, and recording environments.

## 5. Handcrafted Feature Dependency

GoP2Vec depends heavily on manually engineered features, primarily:

* Goodness of Pronunciation (GOP) scores
* i-vector speaker embeddings

Although effective, these handcrafted representations capture only limited acoustic information and cannot fully exploit the rich contextual information available in raw speech.

---

# 🌍 Motivation for Self-Supervised Learning (SSL)

The limitations identified in GoP2Vec naturally motivate the exploration of **Self-Supervised Learning (SSL)** models for pronunciation assessment.

Recent SSL architectures such as:

* **wav2vec 2.0**
* **HuBERT**
* **WavLM**

learn robust speech representations directly from **large-scale unlabeled audio**, eliminating the need for handcrafted pronunciation features.

### Advantages of SSL

* Learns contextual acoustic representations directly from raw speech.
* Reduces dependence on handcrafted acoustic features.
* Produces rich contextual speech representations.
* Captures long-range phonetic dependencies.
* Offers opportunities for improved generalization across speakers, accents, and recording environments.
* Requires significantly less manually annotated pronunciation data for representation learning.

---

# 🔬 Proposed Research Direction

Based on the literature survey, the long-term objective of this research is to investigate whether combining traditional pronunciation confidence measures with contextual SSL representations can improve pronunciation assessment.

## Proposed Hybrid Framework

```text
Speech Audio
     |
     v
HuBERT / wav2vec 2.0
     |
     v
Contextual Embeddings
     |
     +--------------+
     |              |
     v              v
 GOP Features   SSL Features
     |              |
     +-------+------+
             v
       Feature Fusion
             v
    Regression / Transformer
             v
  Pronunciation Score Prediction
```

The initial implementation focuses on building a **strong GOP-based baseline**, which can later be compared against SSL-based pronunciation assessment models.

---

# **Phase III — Experimental Analysis on SpeechOcean762**

## 📂 Dataset

Experiments were conducted on the **SpeechOcean762** pronunciation assessment corpus.

The dataset contains:

* Learner speech recordings
* Phoneme-level annotations
* Word-level pronunciation scores
* Sentence-level pronunciation scores
* Expert human evaluation scores

# 🧪 Methodology

## Step 1 — Parsing Learner Files

Extracted pronunciation files from the SpeechOcean762 corpus.

Each learner file contains:

```text
Phoneme    GOP Score
```

## Step 2 — Data Preprocessing

Parsed more than **2,500 learner pronunciation files** into structured Pandas DataFrames.

## Step 3 — Phoneme-Level Analysis

Computed:

* Average GOP
* Pronunciation variability

Visualized:

* Difficult phonemes
* Easy phonemes
* Pronunciation distributions

## Step 4 — Phoneme Clustering

Applied **K-Means Clustering** using:

* Mean GOP
* Standard Deviation

to group phonemes into clusters representing similar pronunciation characteristics.

## Step 5 — Vowel vs Consonant Analysis

Separated phonemes into:

* Vowels
* Consonants

Studied:

* Pronunciation variability
* Cluster distributions
* Relative pronunciation difficulty

## Step 6 — Word-Level GOP Reconstruction

Using the `_B`, `_I`, and `_E` markers, phonemes belonging to the same word were grouped together.

Word GOP was computed as:

> **Average of the constituent phoneme GOP scores**

## Step 7 — Sentence-Level GOP Reconstruction

Sentence GOP was computed as:

> **Average of all reconstructed Word GOP scores**

This enabled pronunciation assessment at three linguistic levels:

* Phoneme
* Word
* Sentence

# 📊 Human Annotation Comparison

Expert annotations were extracted from **scores.json**.

Machine-derived GOP scores were compared against expert human scores at:

* Phoneme Level
* Word Level
* Sentence Level

using:

* Pearson Correlation
* Spearman Correlation

# 📈 Experimental Findings

### Observed Trend

| Level | Correlation with Human Scores |
|---|---|
| Sentence | Highest |
| Word | Moderate |
| Phoneme | Lowest |

This indicates that **aggregated GOP representations align more closely with human perception than isolated phoneme-level scores.**

# 🔤 Vowel vs Consonant Analysis

Separated all phonemes into:

* Vowels
* Consonants

Measured:

* Independent Pearson Correlations
* Pronunciation Variability
* Cluster Distributions

This analysis provides insight into whether pronunciation assessment behaves differently across major phonetic categories.

# Hierarchical Pronunciation Feature Engineering

Developed a hierarchical feature extraction pipeline from the SpeechOcean762 dataset for pronunciation assessment.

**Phoneme-level features**

* GOP (Goodness of Pronunciation) scores
* Phoneme-level statistical descriptors
* Gaussian Mixture Model (GMM)-based likelihoods
* Right-Gaussian (best pronunciation cluster) log-likelihoods

**Word-level features** (derived from phoneme GOP scores)

* Mean, median, minimum, maximum GOP
* Standard deviation and variance
* GOP range
* Bottom-2 and Top-2 GOP averages
* Number and ratio of negative GOP scores
* Number of GOP scores below predefined thresholds
* Mean absolute deviation
* RMS GOP
* Interquartile range (IQR)
* Skewness and kurtosis
* Phoneme count

**Sentence-level features** (derived from word-level features)

* Mean, median, minimum and maximum word scores
* Standard deviation and variance
* Range
* Bottom-3 and Top-3 word averages
* Total phoneme count
* Mean word length
* Negative word ratio
* IQR, skewness and kurtosis

**Correlation Analysis with Human Expert Scores**

Performed large-scale statistical analysis to determine which automatically extracted pronunciation features best correlate with expert human annotations.

Correlation analysis included:

* Pearson Correlation
* Spearman Rank Correlation

**Evaluated correlations at multiple levels**:

* Phoneme level
* Word level
* Sentence level

Machine-derived features were compared against expert pronunciation scores extracted from the SpeechOcean762 scores.json annotations.

## GOP-based Gaussian Mixture Modeling

Constructed pronunciation models directly from GOP distributions.

**Pipeline**:

1. Collected GOP scores from all learner utterances.
2. Grouped GOP values by phoneme across the entire corpus.
3. Trained a 3-component Gaussian Mixture Model for each phoneme.
4. Identified the Gaussian component with the highest mean as the "good pronunciation" cluster.
5. Computed log-likelihoods of phoneme GOP scores under the good-pronunciation Gaussian.
6. Aggregated likelihoods to obtain word-level and sentence-level pronunciation representations.

These likelihood-based features provide a probabilistic measure of pronunciation quality beyond raw GOP scores.

## Hierarchical Regression Modeling

Investigated hierarchical regression models for pronunciation score prediction.

# Current framework:

```text
Phoneme GOP
     ↓
Statistical Feature Extraction
     ↓
Word-level Regression
     ↓
Sentence-level Regression
```

The objective is to learn pronunciation scores that closely approximate expert human judgments while maintaining feature interpretability.

---

# **Phase IV — Implementation of Phonological Vectors on TIMIT**

## 📚 Research Motivation

Alongside the GOP-based pronunciation assessment experiments, explored phonological representations learned from pretrained self-supervised speech models.

Implemented the methodology proposed in the **Phonological Vectors research paper** using the **TIMIT speech corpus**.

The objective was to investigate how pretrained speech models encode phonological information and how phoneme-level representations can be extracted from their contextual embeddings.

## 🔬 Experimental Methodology

### Step 1 — Speech Representation Extraction

Used pretrained **WavLM-Large** to extract contextual speech representations.

* Extracted hidden representations from all 25 model layers.
* Obtained 1,024-dimensional frame-level embeddings.
* Examined representations across different hidden layers.

### Step 2 — Phoneme-Level Representation Extraction

Implemented the phonological vector extraction methodology.

* Processed speech audio.
* Obtained contextual frame-level embeddings.
* Mapped phonetic segments to their corresponding temporal representations.
* Applied phoneme-level pooling.
* Generated fixed-dimensional phonological representations.

### Step 3 — Experimental Analysis

Conducted experiments using the extracted phonological vectors on TIMIT.

Investigated:

* Phonological information captured across different hidden layers.
* Phoneme-level representation characteristics.
* Information encoded in contextual speech representations.
* Potential applications of phonological vectors in downstream speech processing tasks.

### Step 4 — Results and Observations

Successfully implemented the phonological vector extraction methodology on TIMIT and obtained experimental results.

The experiments provided an initial understanding of the extracted phonological representations and motivated extending the same methodology to non-native English speech.

---

# **Phase V — Extending Phonological Vector Extraction to L2-ARCTIC**

## 📂 Dataset

The next stage involves extending the phonological vector extraction methodology implemented on TIMIT to **L2-ARCTIC**, a non-native English speech corpus.

Unlike TIMIT, L2-ARCTIC contains speech from non-native English speakers with different first-language backgrounds.

This provides an opportunity to investigate phonological representations in second-language speech and explore their potential relevance to automatic pronunciation assessment.

### Dataset Preparation

| Dataset Property | Count |
|---|---:|
| Speakers | 24 |
| Recordings | 26,867 |
| Phonetic Intervals | 944,713 |
| Phoneme Labels | 77 |

### Phonetic Interval Validation

| Category | Count |
|---|---:|
| Valid single-segment intervals | 776,957 |
| Diphthong intervals | 52,883 |
| ER intervals | 21,990 |
| Special intervals | 92,883 |

## 🧪 Experimental Methodology

### Step 1 — Dataset Preparation

* Downloaded and extracted L2-ARCTIC.
* Generated and validated the dataset manifest.
* Parsed phonetic annotations.
* Identified recording files and corresponding phoneme intervals.
* Validated phoneme labels and temporal boundaries.

### Step 2 — Audio Preprocessing

* Loaded individual speech recordings.
* Resampled audio from 44.1 kHz to 16 kHz.
* Prepared audio inputs for WavLM-Large.

### Step 3 — SSL Representation Extraction

Using pretrained WavLM-Large:

* Extracting all 25 hidden states.
* Obtaining 1,024-dimensional frame-level representations.
* Mapping phoneme intervals to their corresponding frame-level embeddings.

### Step 4 — Phonological Vector Extraction

* Identifying frame representations corresponding to individual phonetic intervals.
* Applying phoneme-level pooling.
* Generating fixed-dimensional phonological vectors.
* Maintaining associations between vectors, phoneme labels, speakers, and recordings.

### Step 5 — Experimental Analysis

The extracted representations will be analyzed to investigate:

* Phonological information captured across different hidden layers.
* Phoneme-level representation characteristics.
* Differences in representations across phonemes.
* Effects of non-native speech production.
* Potential relationships between phonological representations and pronunciation quality.

## 📈 Current Progress

* L2-ARCTIC dataset downloaded and extracted.
* Dataset manifest generated and validated.
* 24 speakers and 26,867 recordings indexed.
* 944,713 phonetic intervals parsed.
* Audio resampling pipeline tested.
* WavLM-Large hidden-state extraction tested.
* Initial phoneme-level pooling validated on a sample of 46 intervals.
* Full-scale phonological vector extraction and subsequent analysis are ongoing.

---

# 🔗 Connection to Ongoing Pronunciation Assessment Research

An important motivation behind exploring phonological vectors is to investigate their potential applications in the ongoing work on **Automatic Pronunciation Assessment**.

Traditional GOP-based approaches primarily rely on phoneme-level pronunciation confidence scores, whereas SSL-based representations capture richer contextual acoustic information.

Phonological vectors provide an opportunity to investigate phoneme-level representations beyond handcrafted pronunciation features.

### Potential Research Directions

* Investigating whether phonological vectors capture meaningful phonetic distinctions.
* Exploring the relationship between phonological representations and pronunciation quality.
* Studying speaker and accent variability in extracted representations.
* Exploring the integration of phonological vectors with traditional GOP features.
* Comparing representations extracted from native and non-native speech datasets.
* Investigating their usefulness for downstream pronunciation assessment tasks.

These experiments provide an additional research direction alongside the existing GOP-based pronunciation assessment framework.

---

# 🧪 Research Tools and Technologies

| Category | Tools / Models |
|---|---|
| Programming | Python |
| Deep Learning | PyTorch |
| Speech Models | WavLM-Large, HuBERT, wav2vec 2.0 |
| Speech Processing | Librosa, Torchaudio |
| Data Processing | NumPy, Pandas |
| Machine Learning | Scikit-learn |
| Statistical Analysis | SciPy |
| Visualization | Matplotlib, Seaborn |
| Experimental Environment | Google Colab |

---

# ✅ Current Status

* ✔ Literature Survey Completed
* ✔ Speaker Embedding Evolution Studied
* ✔ GoP2Vec Analysis Completed
* ✔ SSL-based Pronunciation Assessment Reviewed
* ✔ SpeechOcean762 Preprocessing Completed
* ✔ Phoneme-Level GOP Extraction
* ✔ Word-Level GOP Reconstruction
* ✔ Sentence-Level GOP Reconstruction
* ✔ Multi-Level Correlation Analysis
* ✔ Vowel vs Consonant Analysis
* ✔ Hierarchical Pronunciation Feature Engineering
* ✔ GOP-based Gaussian Mixture Modeling
* ✔ Hierarchical Regression Modeling Explored
* ✔ Phonological Vectors Paper Implementation on TIMIT
* ✔ WavLM-Large Hidden-State Extraction on TIMIT
* ✔ Phoneme-Level Representation Extraction on TIMIT
* ✔ Initial Experimental Analysis on TIMIT
* ✔ L2-ARCTIC Dataset Preparation and Validation
* ✔ L2-ARCTIC Phonetic Interval Extraction
* ✔ Initial WavLM-Large Pipeline Testing on L2-ARCTIC
* ⏳ Full-Scale Phonological Vector Extraction on L2-ARCTIC
* ⏳ Cross-Dataset Representation Analysis

---

# 🚀 Future Work

* Complete phonological vector extraction on L2-ARCTIC.
* Analyze phonological representations across different WavLM hidden layers.
* Compare phonological representations extracted from TIMIT and L2-ARCTIC.
* Investigate phoneme-level representation characteristics across native and non-native speech.
* Explore the relationship between phonological representations and pronunciation quality.
* Integrate **HuBERT embeddings** with GOP features.
* Explore Transformer-based pronunciation scoring models.
* Compare SSL embeddings (**HuBERT**, **wav2vec 2.0**, **WavLM**) for pronunciation assessment.
* Develop an interpretable pronunciation assessment framework combining contextual speech representations with phonetic confidence scores.
* Investigate multilingual pronunciation assessment using self-supervised speech representations.
* Explore end-to-end pronunciation assessment without explicit forced alignment.

---

## 👩‍💻 Author

**Riya Paul**

**B.Tech Student | Machine Learning | Speech Processing | Automatic Speech Recognition | Speaker Verification | Pronunciation Assessment**

*"This repository documents my research journey toward building more robust, interpretable, and context-aware Automatic Pronunciation Assessment systems by bridging classical GOP-based techniques with modern Self-Supervised Learning representations."*
