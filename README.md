# 🎙️ Speech Processing Research | Phonological Representations & Automatic Pronunciation Assessment

> Research work at the Language Technologies Research Centre (LTRC), IIIT Hyderabad, exploring phonological representation learning, speech embeddings, and Automatic Pronunciation Assessment.

---

## 📖 Overview

This repository documents my research journey in speech processing, focusing on phonological representations, speaker representation learning, and Automatic Pronunciation Assessment (APA).

The research explores how traditional acoustic approaches and modern Self-Supervised Learning (SSL) models can be used to extract meaningful speech representations and investigate their applications in pronunciation assessment.

### Major Research Directions

1. **Speaker Representation Learning:** Studying the evolution of speaker embeddings, from i-vectors to modern neural architectures.
2. **GOP-based Pronunciation Assessment:** Developing hierarchical pronunciation features and analyzing their relationship with human expert evaluations using SpeechOcean762.
3. **Phonological Vector Extraction:** Implementing the Phonological Vectors research paper using WavLM-Large on the TIMIT dataset.
4. **Cross-Dataset Exploration:** Extending the phonological vector extraction framework to L2-ARCTIC to investigate its applicability to non-native English speech.

---

# 🔬 Research Journey

## Phase I — Speaker Representation Learning

Studied the evolution of speaker representation learning, from classical statistical approaches to modern deep learning architectures.

### 1. Joint Factor Analysis (JFA)
- Speaker and session variability
- Eigenvoice and eigenchannel modeling
- Factor decomposition

### 2. i-Vectors
- Universal Background Model (UBM)
- Baum-Welch Statistics
- Total Variability Space
- Total Variability Matrix (T-Matrix)
- EM algorithm
- Probabilistic Linear Discriminant Analysis (PLDA)

### 3. x-Vectors
- Time Delay Neural Networks (TDNN)
- Context expansion
- Statistics pooling
- Segment-level embeddings
- Speaker classification

### 4. ECAPA-TDNN
- Res2Net blocks
- Squeeze-and-Excitation mechanisms
- Multi-layer Feature Aggregation
- Attentive Statistics Pooling
- Additive Angular Margin Softmax

### 5. R-Vectors
- Room embeddings
- Acoustic environment representation
- Reverberation modeling

---

## Phase II — Literature Survey on Pronunciation Assessment

### GoP2Vec: Global and Local Context-Aware Goodness of Pronunciation Embedding for Pronunciation Assessment

Studied context-aware pronunciation representations and their potential to improve traditional GOP-based pronunciation assessment.

**Topics explored:**
- Goodness of Pronunciation (GOP)
- Global and local context modeling
- Bi-LSTM-based context modeling
- i-vector speaker embeddings
- Pronunciation embeddings
- Pronunciation regression networks

### Limitations Identified
- Speaker information leakage through speaker embeddings.
- Dependence on GOP accuracy and phoneme alignment.
- Potential distortions introduced by artificial data augmentation.
- Limited generalization across speakers and accents.
- Dependence on handcrafted acoustic representations.

### Motivation for SSL-based Approaches

Explored modern speech representation models:

- wav2vec 2.0
- HuBERT
- WavLM

These models learn contextual speech representations from large-scale unlabeled audio and offer opportunities for extracting richer phonetic and phonological information.

---

## Phase III — GOP-Based Pronunciation Assessment on SpeechOcean762

### Dataset

**SpeechOcean762** — a pronunciation assessment corpus containing learner speech recordings and expert annotations.

### Experimental Methodology

**1. Data Preprocessing**
- Parsed learner pronunciation files.
- Extracted phoneme-level GOP scores.
- Structured more than 2,500 learner files into Pandas DataFrames.

**2. Phoneme-Level Analysis**
- Average GOP.
- Pronunciation variability.
- Phoneme difficulty analysis.
- Pronunciation distributions.

**3. Phoneme Clustering**

Applied K-Means clustering using:
- Mean GOP.
- Standard deviation.

**4. Vowel vs Consonant Analysis**
- Pronunciation variability.
- Independent correlation patterns.
- Cluster distributions.
- Relative pronunciation difficulty.

**5. Word-Level GOP Reconstruction**

Grouped phonemes belonging to individual words using boundary markers (_B, _I, _E).

**6. Sentence-Level GOP Reconstruction**

Aggregated word-level scores to obtain sentence-level pronunciation representations.

**7. Human Annotation Comparison**

Compared machine-derived pronunciation features against expert annotations using:
- Pearson Correlation.
- Spearman Rank Correlation.

Evaluated at phoneme, word, and sentence levels.

### Hierarchical Feature Engineering

**Phoneme-level features**
- GOP scores.
- Statistical descriptors.
- GMM-based likelihoods.
- Good-pronunciation Gaussian log-likelihoods.

**Word-level features**
- Mean, median, minimum and maximum GOP.
- Standard deviation and variance.
- GOP range.
- Bottom-2 and Top-2 GOP averages.
- Negative GOP counts and ratios.
- RMS GOP.
- IQR, skewness and kurtosis.
- Phoneme count.

**Sentence-level features**
- Mean and median word scores.
- Minimum and maximum scores.
- Standard deviation and variance.
- Bottom-3 and Top-3 word averages.
- Total phoneme count.
- Mean word length.
- Negative word ratio.
- IQR, skewness and kurtosis.

### GOP-Based Gaussian Mixture Modeling

- Grouped GOP scores by phoneme.
- Trained three-component Gaussian Mixture Models.
- Identified the Gaussian component with the highest mean as the good-pronunciation cluster.
- Computed log-likelihoods under the selected Gaussian component.
- Aggregated likelihood-based representations at word and sentence levels.

### Hierarchical Regression Modeling

Explored regression-based pronunciation score prediction using:

```text
Phoneme GOP
     ↓
Statistical Feature Extraction
     ↓
Word-Level Regression
     ↓
Sentence-Level Regression
```

---

## Phase IV — Phonological Vector Extraction on TIMIT

### Research Motivation

Following the exploration of GOP-based pronunciation assessment, investigated phonological representations learned from pretrained speech models.

Implemented the methodology proposed in the **Phonological Vectors research paper** using the TIMIT speech corpus.

### Experimental Framework

**1. Speech Representation Extraction**
- Used pretrained WavLM-Large.
- Extracted representations from all 25 hidden states.
- Obtained 1,024-dimensional frame-level embeddings.

**2. Phoneme-Level Representation Extraction**
- Processed speech audio.
- Obtained contextual frame-level embeddings.
- Mapped phonetic segments to temporal representations.
- Applied phoneme-level pooling.
- Generated fixed-dimensional phonological representations.

**3. Experimental Analysis**
- Investigated phonological information across different hidden layers.
- Analyzed phoneme-level representations.
- Explored the characteristics of extracted phonological vectors.
- Examined their potential applications in downstream speech processing tasks.

**4. Experimental Results**

Successfully implemented and executed the phonological vector extraction pipeline on TIMIT and obtained experimental results.

The initial experiments provided insights into the extracted representations and motivated extending the methodology to non-native English speech.

---

## Phase V — Phonological Vector Extraction on L2-ARCTIC

### Research Motivation

Following the implementation on TIMIT, the next step is to extend the same phonological vector extraction methodology to **L2-ARCTIC**.

Unlike TIMIT, L2-ARCTIC contains non-native English speech produced by speakers with different first-language backgrounds.

This makes it particularly relevant for investigating phonological representations in second-language speech and exploring their potential applications in pronunciation assessment.

### Dataset Preparation

| Dataset Property | Count |
|---|---:|
| Speakers | 24 |
| Recordings | 26,867 |
| Phonetic Intervals | 944,713 |
| Phoneme Labels | 77 |

**Phonetic interval validation:**

| Category | Count |
|---|---:|
| Valid single-segment intervals | 776,957 |
| Diphthong intervals | 52,883 |
| ER intervals | 21,990 |
| Special intervals | 92,883 |

### Experimental Pipeline

**1. Dataset Preparation**
- Downloaded and extracted L2-ARCTIC.
- Generated and validated the dataset manifest.
- Parsed phonetic annotations.
- Identified recording files and corresponding phoneme intervals.
- Validated phoneme labels and temporal boundaries.

**2. Audio Preprocessing**
- Loaded individual speech recordings.
- Resampled audio from 44.1 kHz to 16 kHz.
- Prepared audio inputs for WavLM-Large.

**3. SSL Representation Extraction**

Using pretrained WavLM-Large:
- Extracting all 25 hidden states.
- Obtaining 1,024-dimensional frame-level representations.
- Mapping phoneme intervals to corresponding frame-level embeddings.

**4. Phonological Vector Extraction**
- Identifying frame representations corresponding to individual phonetic intervals.
- Applying phoneme-level pooling.
- Generating fixed-dimensional phonological vectors.
- Maintaining associations between vectors, phoneme labels, speakers, and recordings.

**5. Experimental Analysis**

Investigating:
- Phonological information captured across different hidden layers.
- Phoneme-level representation characteristics.
- Differences in representations across phonemes.
- Effects of non-native speech production.
- Potential relationships between phonological representations and pronunciation quality.

### Current Progress

- [x] L2-ARCTIC dataset downloaded and extracted.
- [x] Dataset manifest generated and validated.
- [x] 24 speakers and 26,867 recordings indexed.
- [x] 944,713 phonetic intervals parsed.
- [x] Audio resampling pipeline tested.
- [x] WavLM-Large hidden-state extraction tested.
- [x] Initial phoneme-level pooling validation on 46 intervals.
- [ ] Full-scale phonological vector extraction.
- [ ] Hidden-layer analysis.
- [ ] Phoneme-level representation analysis.
- [ ] Cross-dataset comparison with TIMIT.
- [ ] Investigation of pronunciation assessment applications.

---

## Phase VI — Connecting Phonological Representations with Pronunciation Assessment

An important motivation behind this research is to investigate how phonological vectors can contribute to ongoing Automatic Pronunciation Assessment research.

Traditional GOP-based approaches primarily rely on phoneme-level pronunciation confidence scores, whereas SSL-based representations capture richer contextual acoustic information.

Phonological vectors provide an opportunity to investigate phoneme-level representations beyond handcrafted pronunciation features.

### Potential Research Directions

1. **Phonological Representation Analysis:** Investigating whether extracted phonological vectors capture meaningful phonetic distinctions.
2. **Pronunciation Quality Analysis:** Exploring whether phonological representations contain information relevant to pronunciation quality.
3. **Speaker and Accent Variability:** Investigating the effects of speaker identity, L1 background, and accent variation.
4. **Feature Integration:** Exploring the combination of phonological vectors with traditional GOP features.
5. **Cross-Dataset Generalization:** Comparing representations extracted from TIMIT and L2-ARCTIC.

### Conceptual Research Pipeline

```text
                 Speech Audio
                      |
                      v
             Pretrained WavLM-Large
                      |
                      v
          Contextual Frame-Level Embeddings
                      |
                      v
              Phoneme-Level Pooling
                      |
                      v
               Phonological Vectors
                      |
                      v
              Representation Analysis
                      |
                      v
        Pronunciation Assessment / Downstream Tasks
```

This is an exploratory research direction rather than a finalized pronunciation assessment architecture.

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

# 🚀 Future Research Directions

- Complete phonological vector extraction on L2-ARCTIC.
- Analyze phonological representations across different WavLM hidden layers.
- Investigate phoneme-level representation separability.
- Compare native and non-native speech representations.
- Study the influence of L1 background on phonological representations.
- Explore phonological vectors for pronunciation quality prediction.
- Investigate the integration of GOP features and SSL-based phonological representations.
- Explore speaker-invariant phonological representation learning.
- Develop interpretable and context-aware pronunciation assessment frameworks.

---

## 👩‍💻 Author

**Riya Paul**

B.Tech Student | Electrical Engineering | Machine Learning | Speech Processing | Automatic Speech Recognition | Phonological Representation Learning | Automatic Pronunciation Assessment

*This repository documents my ongoing research journey toward understanding robust phonological representations from speech, exploring their behavior across native and non-native speech datasets, and investigating their potential applications in automatic pronunciation assessment.*
