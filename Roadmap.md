---
tags:
  - dsp
  - roadmap
  - journey
  - study-plan
course: Digital Signal Processing (FUM AI)
status: in_progress
date: 2026-11-27
---

# Digital Signal Processing — Study Journey & Milestone Roadmap 🧭

> [!abstract] Your Learning Journey
> This roadmap guides your step-by-step progression through graduate-level Digital Signal Processing. Each milestone builds directly upon earlier concepts, moving from foundational discrete sequences up to modern deep learning representations (Audio Spectrogram Transformers, Whisper, and Anti-Aliased CNNs).

---

## 🗺️ Master Dependency Graph & Learning Flow

```mermaid
flowchart TD
    subgraph M1["Phase 1: Foundations"]
        S1["01.1 Sequences & Elementary Signals"] --> S2["01.2 LTI Systems & Stability"]
        S2 --> S3["01.3 Convolution & Difference Equations"]
        S3 --> S4["01.4 Frequency Response, DTFT & 2D Systems"]
    end

    subgraph M2["Phase 2: Complex Frequency Domain"]
        S4 --> Z1["02.1 z-Transform & ROC Properties"]
        Z1 --> Z2["02.2 Transfer Function & Pole-Zero Analysis"]
        Z2 --> Z3["02.3 Inverse z-Transform Methods"]
        Z3 --> Z4["02.4 Properties & Minimum-Phase Systems"]
    end

    subgraph M3["Phase 3: Continuous-Digital Interface"]
        S4 --> C1["03.1 Periodic Sampling & Nyquist Criterion"]
        C1 --> C2["03.2 Sinc Interpolation & Reconstruction"]
        C2 --> C3["03.3 Discrete Processing of Continuous Signals"]
        C3 --> C4["03.4 Quantization Noise & 6 dB/bit Rule"]
    end

    subgraph M4["Phase 4: Multirate DSP"]
        C3 --> MR1["04.1 Decimation & Downsampling"]
        MR1 --> MR2["04.2 Upsampling & Rational Conversion"]
        MR2 --> MR3["04.3 Polyphase Decomposition & QMF Banks"]
    end

    subgraph M5["Phase 5: Discrete Fourier & Fast Algorithms"]
        S4 --> D1["05.1 DFS & DFT Mathematical Foundations"]
        D1 --> D2["05.2 Circular Convolution & Fast Block Filtering"]
        D2 --> D3["05.3 Radix-2 DIT & DIF FFT Algorithms"]
        D3 --> D4["05.4 Practical Spectral Analysis & Windowing"]
    end

    subgraph M6["Phase 6: Digital Filter Design"]
        Z2 --> F1["06.1 Specifications & Analog Prototypes"]
        F1 --> F2["06.2 IIR Design & Bilinear Transformation"]
        Z4 --> F3["06.3 Linear-Phase FIR Design & Parks-McClellan"]
        F2 --> F4["06.4 Realization Structures & Finite Wordlength"]
        F3 --> F4
    end

    subgraph M7["Phase 7: Time-Frequency & Audio AI"]
        D4 --> TF1["07.1 STFT & Spectrogram Analysis"]
        TF1 --> TF2["07.2 Mel-Scale Filterbanks & Cochlear Models"]
        TF2 --> TF3["07.3 MFCCs, Whisper & Audio Transformers"]
    end

    subgraph M8["Phase 8: Advanced Modeling & Deep Learning"]
        MR3 --> A1["08.1 Autoregressive Models & Yule-Walker"]
        F4 --> A1
        A1 --> A2["08.2 Levinson-Durbin Recursion & Lattice Filters"]
        A2 --> A3["08.3 2D Wavelets, Anti-Aliased CNNs & Neural DSP"]
        TF3 --> A3
    end

    classDef phase fill:#f8f9fa,stroke:#1971c2,stroke-width:2px;
    classDef milestone fill:#e7f5ff,stroke:#1864ab,stroke-width:1px;
    class M1,M2,M3,M4,M5,M6,M7,M8 phase;
```

---

## 🎯 Structured Milestone Journey

### 📍 Milestone 1: Discrete Foundations & Difference Equations
*Focus: Master integer indexing, impulse response, superposition, BIBO stability proofs, and manual convolution.*
- [ ] Understand difference between continuous $x(t)$ and discrete $x[n]$
- [ ] Prove BIBO stability condition: $\sum |h[n]| < \infty$
- [ ] Master manual convolution summation: Flip, Shift, Multiply, Sum
- [ ] Solve linear constant-coefficient difference equations recursively
- [ ] Plot 1D sequences and 2D spatial image filters in Python

### 📍 Milestone 2: The Complex z-Plane & Stability Criteria
*Focus: Connect the unit circle to the DTFT, analyze poles and zeros, and master the ROC.*
- [ ] Derive z-transform for right-sided and left-sided exponential sequences
- [ ] Master the 6 geometric rules of the Region of Convergence (ROC)
- [ ] Understand why Causal + Stable $\iff$ all poles strictly inside the unit circle ($|p_k| < 1$)
- [ ] Inspect diagram: `![[Z-Plane-ROC-Pole-Zero.excalidraw|750]]`
- [ ] Execute partial fraction expansions with distinct and repeated poles
- [ ] Decompose systems into Minimum-Phase and All-Pass components

### 📍 Milestone 3: The Sampling Bridge & Analog-Digital Interfacing
*Focus: Understand continuous-time spectral replication, aliasing foldover, sinc interpolation, and quantization.*
- [ ] Trace frequency mapping: $\omega = \Omega T$, Nyquist rate $\Omega_s > 2\Omega_N$
- [ ] Inspect diagram: `![[Sampling-And-Reconstruction.excalidraw|750]]`
- [ ] Derive Whittaker-Shannon sinc interpolation formula
- [ ] Understand Zero-Order Hold (ZOH) frequency droop and analog compensation
- [ ] Inspect master architecture: `![[DSP-System-Model.excalidraw|800]]`
- [ ] Derive the $6.02 B + 1.76\text{ dB}$ SQNR quantization noise formula

### 📍 Milestone 4: Multirate Systems & Efficient Polyphase Filtering
*Focus: Sample rate conversion in software without analog conversion; computational optimizations.*
- [ ] Derive downsampling spectrum stretching: $X_d(e^{j\omega}) = \frac{1}{M}\sum X(e^{j(\omega - 2\pi k)/M})$
- [ ] Inspect diagram: `![[Multirate-Decimation-Interpolation.excalidraw|750]]`
- [ ] Prove the Noble Identities for decimation and interpolation
- [ ] Implement Type-1 polyphase decomposition and verify $M$-fold compute reduction
- [ ] Analyze two-channel Quadrature Mirror Filter (QMF) aliasing cancellation

### 📍 Milestone 5: The Discrete Fourier Transform & FFT Computing Engine
*Focus: Transition from continuous math to finite discrete computation on GPUs/CPUs.*
- [ ] Formulate the DFT matrix $\mathbf{F}_N$ and verify unitarity
- [ ] Contrast circular convolution with linear convolution; verify zero-padding $N \ge L + P - 1$
- [ ] Implement fast block convolution: Overlap-Add (OLA) and Overlap-Save (OLS)
- [ ] Trace Cooley-Tukey Radix-2 butterfly signal flow graph ($O(N\log N)$)
- [ ] Evaluate window functions (Hann, Hamming, Blackman, Kaiser) and quantify spectral leakage

### 📍 Milestone 6: Practical Digital Filter Design (IIR & FIR)
*Focus: Synthesize stable digital filters meeting industrial passband/stopband tolerance bands.*
- [ ] Compute order and pole locations for analog Butterworth prototypes
- [ ] Design digital IIR filters using Bilinear Transformation with frequency pre-warping
- [ ] Classify Types I, II, III, and IV linear-phase FIR filters
- [ ] Design optimal equiripple FIR filters via Parks-McClellan / Remez exchange
- [ ] Implement filters in Cascade Second-Order Sections (SOS) to avoid coefficient quantization instability

### 📍 Milestone 7: Time-Frequency Audio Analysis & Deep Learning Frontends
*Focus: Audio and speech representations in modern artificial intelligence systems.*
- [ ] Formulate the Short-Time Fourier Transform (STFT) and Heisenberg-Gabor uncertainty bound
- [ ] Generate narrowband (harmonic-resolving) vs wideband (glottal-resolving) spectrograms
- [ ] Construct triangular Mel filterbank matrices matching human cochlear frequency sensitivity
- [ ] Compute Log-Mel Spectrograms and Mel-Frequency Cepstral Coefficients (MFCC)
- [ ] Connect representations to OpenAI Whisper, Wav2Vec 2.0, and Audio Spectrogram Transformers

### 📍 Milestone 8: Parametric Signal Modeling & Modern Neural DSP
*Focus: All-pole modeling, linear prediction, speech vocoders, and deep learning connections.*
- [ ] Derive the Yule-Walker normal equations using the Orthogonality Principle
- [ ] Implement the Levinson-Durbin recursion ($O(p^2)$ complexity)
- [ ] Prove all-pole stability from reflection coefficients: $|k_m| < 1$
- [ ] Connect 2D separable filtering and wavelets to Convolutional Neural Networks
- [ ] Implement anti-aliased BlurPool layers in PyTorch to restore shift-invariance

---

## ⏱️ Recommended Study Pace (14-Week Academic Plan)

| Week | Focus Module | Core Notes & Readings | Key Deliverables & Coding Tasks |
| :--- | :--- | :--- | :--- |
| **Week 1** | Module 01: Sequences & Systems | [[01.1 - Sequences and Elementary Signals|01.1]], [[01.2 - Linear Time-Invariant Systems and Properties|01.2]] | Sequence plotting in NumPy, BIBO stability proofs |
| **Week 2** | Module 01: Convolution & DTFT | [[01.3 - Convolution Summation and Difference Equations|01.3]], [[01.4 - Frequency Response, DTFT and 2D Systems|01.4]] | Manual convolution vs `np.convolve`, 2D image filtering |
| **Week 3** | Module 02: z-Transform Fundamentals | [[02.1 - Definition, Geometric Series, and Region of Convergence|02.1]], [[02.2 - System Transfer Function, Stability, and Causality|02.2]] | Pole-zero constellation plotting, stability checks |
| **Week 4** | Module 02: Inversion & Special Systems | [[02.3 - Inverse z-Transform Techniques|02.3]], [[02.4 - Properties of the z-Transform and Special Systems|02.4]] | Partial fraction expansion, minimum-phase decomposition |
| **Week 5** | Module 03: Sampling & Reconstruction | [[03.1 - Periodic Sampling and Nyquist-Shannon Theorem|03.1]], [[03.2 - Signal Reconstruction and D-C Conversion|03.2]] | Aliasing simulations, sinc interpolation in Python |
| **Week 6** | Module 03: Processing & Quantization | [[03.3 - Discrete-Time Processing of Continuous-Time Signals|03.3]], [[03.4 - Quantization, Coding, and A-D Conversion Noise|03.4]] | Digital differentiator, audio quantization listening tests |
| **Week 7** | Module 04: Multirate & Decimation | [[04.1 - Decimation, Downsampling, and Anti-Aliasing|04.1]], [[04.2 - Upsampling, Interpolation, and Rational Rate Conversion|04.2]] | Downsampling/upsampling audio in `scipy.signal` |
| **Week 8** | Module 04: Polyphase & QMF | [[04.3 - Polyphase Decomposition and Filter Banks|04.3]] | Polyphase FIR implementation, compute benchmark |
| **Week 9** | Module 05: DFS, DFT & Convolution | [[05.1 - Discrete Fourier Series and DFT Foundations|05.1]], [[05.2 - DFT Properties and Circular Convolution|05.2]] | Overlap-Add (OLA) streaming convolution script |
| **Week 10** | Module 05: FFT & Spectral Windows | [[05.3 - Fast Fourier Transform Algorithms (Radix-2 DIT and DIF)|05.3]], [[05.4 - Practical Spectral Analysis, Windows, and Leakage|05.4]] | Cooley-Tukey butterfly recursion from scratch |
| **Week 11** | Module 06: IIR & FIR Filter Design | [[06.1 - Filter Specifications and Classical Analog Prototypes|06.1]], [[06.2 - IIR Filter Design (Impulse Invariance and Bilinear Transformation)|06.2]], [[06.3 - FIR Filter Design (Windowing and Parks-McClellan)|06.3]] | Bilinear transform design vs Parks-McClellan FIR |
| **Week 12** | Module 06: Realization & Quantization | [[06.4 - Filter Realization Structures and Quantization Effects|06.4]] | Second-Order Sections (SOS) quantization simulation |
| **Week 13** | Module 07: Audio AI & Spectrograms | [[07.1 - Short-Time Fourier Transform and Spectrograms|07.1]], [[07.2 - Auditory Representations and Mel-Scale Filterbanks|07.2]], [[07.3 - MFCCs, Audio Feature Extraction, and AI Applications|07.3]] | PyTorch Log-Mel & MFCC pipeline, Whisper comparison |
| **Week 14** | Module 08: Parametric & Modern Topics | [[08.1 - Parametric Spectral Estimation and Autoregressive Models|08.1]], [[08.2 - Levinson-Durbin Recursion and Lattice Filters|08.2]], [[08.3 - 2D Signals, Wavelets, and Deep Learning Connections|08.3]] | Levinson-Durbin LPC vocoder, Anti-aliased BlurPool layer |

---

## 📈 Overall Vault Completion Tracker
To mark your progress, simply check off the items in [[Syllabus|Syllabus]] or the milestones above inside Obsidian!
