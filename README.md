# Calibration Robustness and Event-Level Performance of Patient-Specific ECG Anomaly Detection

### An Evaluation Using the MIT-BIH Arrhythmia Database

## Overview

This research investigates the calibration robustness and event-level detection performance of a patient-specific ECG anomaly detection framework using the MIT-BIH Arrhythmia Database.

The study evaluates how baseline estimation, calibration duration, feature representation, and temporal decision-making influence the detection of abnormal ECG events. A multi-feature framework was implemented in MATLAB/Simulink and independently reproduced through an offline evaluation pipeline.

Rather than focusing solely on window-level classification, the research emphasizes event-level performance, false-alarm burden, and detection latency to examine the practical behaviour of patient-specific ECG anomaly detection.

## Major Research Contributions

The principal contributions of this study are:

1. **Patient-Specific ECG Anomaly Detection Framework:** Implementation of a multi-feature anomaly detection architecture combining ECG preprocessing, a four-band filter bank, six-dimensional feature extraction, patient-specific baseline comparison, and a temporal safety-state mechanism.

2. **Simulink–Offline Numerical Equivalence:** Development and verification of an independent offline evaluation pipeline against the original MATLAB/Simulink implementation. Numerical equivalence was demonstrated across three test records, with a state-match fraction of 1.00.

3. **Comparative Calibration Robustness Evaluation:** Systematic comparison of four calibration configurations, including the original baseline, deployable mean–standard deviation (Mean–SD), deployable median–median absolute deviation (Median–MAD), and oracle normal-only calibration.

4. **Calibration Duration and Contamination Analysis:** Investigation of calibration periods ranging from 60 to 600 seconds and examination of how non-normal observations within calibration intervals may influence baseline estimation.

5. **Feature Ablation and Decision-Logic Analysis:** Evaluation of individual feature contributions, including relative frequency-band energies, logarithmic total energy, and sample entropy (SampEn), alongside the temporal finite-state machine.

6. **Event-Level Performance Evaluation:** Assessment using event sensitivity, false alarms per hour, detection latency, and window-level AUC to distinguish event detection capability from conventional window-level discrimination.

## Methodology

The framework processes ECG signals through a multi-stage signal-processing and anomaly detection pipeline.

- **Preprocessing:** ECG signals are filtered within a nominal 0.5–40 Hz range.
- **Frequency Decomposition:** A four-band filter bank extracts complementary frequency-domain characteristics.
- **Feature Extraction:** Six features are calculated, comprising four relative band-energy features, logarithmic total energy, and sample entropy.
- **Patient-Specific Calibration:** Baseline feature statistics are estimated using alternative calibration strategies.
- **Anomaly Scoring:** Standardized feature deviations are combined into an anomaly score.
- **Temporal Decision Mechanism:** A three-state safety mechanism (Normal, Suspect, and Alarm) applies temporal hysteresis to the anomaly scores.
- **Reference Comparison:** An independent RR-based detector is implemented as a comparator.

Each feature window contains 720 samples (2 seconds), with a 180-sample (0.5-second) hop length. The original Simulink decision logic was retained during offline evaluation.

## Dataset and Experimental Design

**Dataset:** MIT-BIH Arrhythmia Database (Version 1.0.0)

The evaluation uses all 48 recordings from the MIT-BIH Arrhythmia Database, representing 47 subjects. The first ECG channel was used for the experimental analysis.

The records were allocated into three groups:

| Dataset partition | Records | Purpose |
|---|---:|---|
| Development | 23 | Threshold selection |
| Test | 21 | Primary performance evaluation |
| Paced | 4 | Separate analysis |

The primary test evaluation covered **1,416 target ectopic events** across 21 records.

Two detection targets were considered:

- **T1:** Detection of supraventricular, ventricular, and fusion ectopic beats.
- **T2:** Detection of ventricular ectopic beats only.

**Dataset source:** [MIT-BIH Arrhythmia Database – PhysioNet](https://physionet.org/content/mitdb/1.0.0/)

**Dataset DOI:** [10.13026/C2F305](https://doi.org/10.13026/C2F305)

The dataset is not included in this repository and must be obtained separately from PhysioNet.

## Major Experimental Findings

### 1. Calibration Strategy Comparison

The calibration strategies produced different trade-offs between event sensitivity and false-alarm burden.

| Calibration strategy | Macro event sensitivity | False alarms/hour |
|---|---:|---:|
| Original | 0.48% | 2.56 |
| Mean–SD | 2.50% | 13.37 |
| Median–MAD | 1.44% | 5.26 |
| Oracle normal-only | 0.00% | 1.42 |

Median–MAD calibration provided a lower false-alarm rate than Mean–SD calibration, while Mean–SD achieved higher macro event sensitivity. Neither deployable strategy demonstrated consistently strong event detection.

### 2. Feature Ablation

Feature ablation revealed that individual features did not contribute equally to event-level performance.

Removing sample entropy while retaining the four band-energy features and logarithmic total energy increased macro event sensitivity from **1.44% to 2.80%**. However, pooled event sensitivity remained unchanged at 0.57%.

This indicates that the current sample entropy implementation did not improve event-level detection in the evaluated configuration.

### 3. Calibration Duration

Calibration periods of 60, 120, 180, 300, and 600 seconds were investigated.

The results showed that longer calibration did not consistently improve detection performance. Both sensitivity and false-alarm rates varied depending on the calibration estimator and duration.

### 4. Calibration Contamination

The study examined non-normal annotations occurring within calibration intervals. Their presence varied across records, highlighting the importance of calibration-data quality when estimating patient-specific baseline statistics.

However, the observed results do not establish a causal relationship between calibration contamination and detection performance.

### 5. Implementation Equivalence

The offline evaluation pipeline achieved numerical equivalence with the original Simulink implementation on three evaluated records, with a state-match fraction of 1.00 for each record.

This verification supported the use of the offline implementation for the larger experimental evaluation.

## Key Findings and Research Implications

The experimental findings highlight several important observations:

- Calibration estimator selection substantially influences the sensitivity–false-alarm trade-off.
- Median–MAD calibration offers a comparatively lower false-alarm burden than Mean–SD in the evaluated configuration.
- Longer calibration periods do not necessarily produce better detection performance.
- Feature composition and temporal decision logic materially affect event-level outcomes.
- Window-level AUC alone does not adequately represent event-level detection capability.
- Patient-specific baseline quality remains an important consideration for reliable ECG anomaly detection.

**Important limitation:** The evaluated framework demonstrated limited event-level detection sensitivity. The findings should therefore be interpreted as an experimental assessment of the implemented architecture, not as evidence of a clinically validated diagnostic system.

## Research Archive and Publication

- **Zenodo Archive:** [https://zenodo.org/records/24418342](https://zenodo.org/records/24418342)
- **ResearchGate:** [View Research Publication](https://www.researchgate.net/publication/418163760_Calibration_Robustness_and_Event-Level_Performance_of_Patient-Specific_ECG_Anomaly_Detection_An_Evaluation_Using_the_MIT-BIH_Arrhythmia_Database)

## Researcher Profiles

- **Google Scholar:** [Researcher Profile](https://scholar.google.com/citations?hl=en&user=_Zax20cAAAAJ)
- **ORCID:** [0009-0000-3721-7631](https://orcid.org/0009-0000-3721-7631)

## Acknowledgements

The authors acknowledge PhysioNet and the creators of the MIT-BIH Arrhythmia Database for providing an important publicly accessible resource for ECG research and algorithmic evaluation.

## License and Data Usage

The repository does not currently specify an open-source license. The MIT-BIH Arrhythmia Database is subject to its own dataset license and attribution requirements. Users should consult the original PhysioNet source before using or redistributing the dataset.
