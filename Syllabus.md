---
tags:
  - dsp
  - syllabus
  - index
  - master-curriculum
course: Digital Signal Processing (FUM AI)
status: in_progress
date: 2026-11-27
---

# Digital Signal Processing — Course Syllabus & Master Curriculum 🎛️

> [!abstract] Course Details & Academic Context
> * **Course:** Digital Signal Processing (DSP) for MSc Students in Artificial Intelligence
> * **Instructor:** Dr. Abedin Vahedian (`vahedian@um.ac.ir`) | **Portal:** `vu.um.ac.ir`
> * **Institution:** Ferdowsi University of Mashhad (FUM) — Session I, 1405 / Fall 2026
> * **Assessment:** End-of-Session Exam (`10`), Project (`5`), Seminar (`3`), Paper Review (`2`)
> * **Primary Text:** Alan V. Oppenheim & Ronald W. Schafer, *Discrete-Time Signal Processing* (3rd Ed.)
> * **Python Companion:** Allen B. Downey, *Digital Signal Processing in Python (ThinkDSP v1.1.4)*
> * **Lecture Slides:** `DSP1.ppt` (Signals, LTI, DTFT, 2D), `DSP2.PPT` ($z$-Transform & ROC), `DSP3.PPT` (Sampling, Multirate & Quantization)
> * **Interactive Roadmap:** [[Roadmap|🗺️ Interactive Study Roadmap & Milestone Tracker]]
> * **Vault Diagrams & Plots:** Stored in [[Assets/|Assets/]] (Excalidraw schemas + annotated SVG/PNG plots)

---

## 📚 Primary Textbooks & Reference Literature
* **[O&S-3rd]** **Alan V. Oppenheim & Ronald W. Schafer** (2009). *Discrete-Time Signal Processing* (3rd Edition). Prentice Hall / Pearson.
* **[P&M-4th]** **John G. Proakis & Dimitris G. Manolakis** (2007). *Digital Signal Processing: Principles, Algorithms, and Applications* (4th Edition). Pearson.
* **[R&S-Speech]** **Lawrence R. Rabiner & Ronald W. Schafer** (2010). *Theory and Applications of Digital Speech Processing*. Prentice Hall.
* **[Mallat-Wavelet]** **Stéphane Mallat** (2008). *A Wavelet Tour of Signal Processing: The Sparse Way* (3rd Edition). Academic Press.

---

## 🗺️ Master Curriculum & Interactive Checklists

### Module 01: Discrete-Time Signals, Systems & Frequency Domain
Focuses on sequence fundamentals, system properties, discrete convolution, difference equations, and the Discrete-Time Fourier Transform (DTFT). Includes 2D spatial filtering for AI vision.

* [ ] **[[01.1 - Sequences and Elementary Signals|01.1 Sequences and Elementary Signals]]**
  * Independent variable $n \in \mathbb{Z}$, elementary sequences: $\delta[n]$, $u[n]$, real and complex exponentials $a^n u[n]$, sinusoids $A\cos(\omega_0 n + \phi)$.
  * Continuous vs. discrete periodicity condition: $\omega_0 / 2\pi = k/N$.
  * High vs. low discrete frequencies ($\omega = \pi$ highest oscillation vs. $\omega = 0, 2\pi$ DC).
  * *Slide Mapping:* `DSP1.ppt` (Slides 4–15) | *Textbook:* O&S Ch. 2.1–2.2.
* [ ] **[[01.2 - Linear Time-Invariant Systems and Properties|01.2 Linear Time-Invariant Systems and Properties]]**
  * Mathematical system operator $T\{\cdot\}$, superposition principle (Linearity), and Time-Invariance (Shift-Invariance).
  * System properties: Memoryless vs. Dynamic, Causality ($h[n] = 0$ for $n < 0$), Accumulator system.
  * Bounded-Input Bounded-Output (BIBO) stability theorem: absolute summability $\sum_{n=-\infty}^\infty |h[n]| < \infty$.
  * *Slide Mapping:* `DSP1.ppt` (Slides 16–30, 40–45) | *Textbook:* O&S Ch. 2.3–2.4.
* [ ] **[[01.3 - Convolution Summation and Difference Equations|01.3 Convolution Summation and Difference Equations]]**
  * Sifting property and derivation of discrete convolution sum $y[n] = x[n] * h[n] = \sum x[k] h[n-k]$.
  * Algebraic properties: Commutative, Associative, Distributive; Interconnected cascade and parallel systems.
  * Linear Constant-Coefficient Difference Equations (LCCDE) and recursive computation under initial rest.
  * *Slide Mapping:* `DSP1.ppt` (Slides 31–54) | *Textbook:* O&S Ch. 2.4–2.5.
* [ ] **[[01.4 - Frequency Response, DTFT and 2D Systems|01.4 Frequency Response, DTFT and 2D Systems]]**
  * Complex exponentials as eigenfunctions of LTI systems: $T\{e^{j\omega n}\} = H(e^{j\omega}) e^{j\omega n}$.
  * Frequency response $H(e^{j\omega}) = |H(e^{j\omega})| e^{j \angle H(e^{j\omega})}$, magnitude, phase, group delay.
  * DTFT analysis and synthesis integrals, convergence conditions, Hermitian conjugate symmetry for real sequences.
  * Operational theorems: Time shifting, Frequency shifting, Convolution theorem, Parseval's energy relation.
  * 2D sequences, 2D convolution, 2D DTFT, and spatial domain image filtering (lowpass smoothing vs. highpass edge sharpening).
  * *Slide Mapping:* `DSP1.ppt` (Slides 55–90) | *Textbook:* O&S Ch. 2.6–2.9.

---

### Module 02: The z-Transform & Transform Analysis of LTI Systems
Generalizes frequency analysis to the entire complex plane. Connects pole-zero constellations and Region of Convergence (ROC) to system causality, stability, and minimum-phase structures.

* [ ] **[[02.1 - Definition, Geometric Series, and Region of Convergence|02.1 Definition, Geometric Series, and Region of Convergence]]**
  * Bilateral z-transform: $X(z) = \sum_{n=-\infty}^\infty x[n] z^{-n}$, relation to DTFT ($z = r e^{j\omega}$).
  * Geometric series formula $\sum_{n=0}^\infty \alpha^n = \frac{1}{1 - \alpha}$ for $|\alpha| < 1$.
  * Right-sided ($a^n u[n] \leftrightarrow \frac{1}{1 - a z^{-1}}, |z| > |a|$) vs. Left-sided ($-a^n u[-n-1] \leftrightarrow \frac{1}{1 - a z^{-1}}, |z| < |a|$).
  * 6 Fundamental geometric properties of the Region of Convergence (ROC).
  * *Slide Mapping:* `DSP2.PPT` (Slides 1–21) | *Textbook:* O&S Ch. 3.1–3.2.
* [ ] **[[02.2 - System Transfer Function, Stability, and Causality|02.2 System Transfer Function, Stability, and Causality]]**
  * Transfer function $H(z) = B(z)/A(z)$, pole-zero constellation in the complex $z$-plane.
  * Stability Theorem: LTI system is BIBO stable $\iff$ ROC contains the unit circle $|z| = 1$.
  * Causality Theorem: LTI system is causal $\iff$ ROC extends outward from the outermost pole to $\infty$.
  * Causal + Stable criterion: **All poles lie strictly inside the unit circle** ($|p_k| < 1$).
  * Geometric pole-zero evaluation of frequency response (vector ratio to unit circle).
  * *Slide Mapping:* `DSP2.PPT` (Slides 22–28) | *Diagram:* `![[Z-Plane-ROC-Pole-Zero.excalidraw|800]]` | *Textbook:* O&S Ch. 3.2, 5.1–5.3.
* [ ] **[[02.3 - Inverse z-Transform Techniques|02.3 Inverse z-Transform Techniques]]**
  * Complex contour integration: Cauchy Residue Theorem $x[n] = \frac{1}{2\pi j} \oint_C X(z) z^{n-1} dz$.
  * Partial Fraction Expansion (PFE) for distinct poles and multiple-order repeated poles.
  * Power series expansion (polynomial long division for right-sided vs. left-sided sequences).
  * *Slide Mapping:* `DSP2.PPT` (Slides 29–38) | *Textbook:* O&S Ch. 3.3.
* [ ] **[[02.4 - Properties of the z-Transform and Special Systems|02.4 Properties of the z-Transform and Special Systems]]**
  * Properties: Linearity, Time shift $z^{-n_0}$, Exponential scaling $X(z/z_0)$, Differentiation $-z \frac{dX}{dz}$, Convolution, Initial Value Theorem.
  * All-Pass Systems: $|H_{ap}(e^{j\omega})| = 1$, pole-zero reciprocal conjugate pairs $z_k = 1/p_k^*$, phase equalizers.
  * Minimum-Phase Systems: All poles and all zeros inside unit circle, minimum phase delay, minimum group delay.
  * Canonical All-Pass / Minimum-Phase decomposition: $H(z) = H_{min}(z) H_{ap}(z)$.
  * *Slide Mapping:* `DSP2.PPT` (Slide 39) | *Textbook:* O&S Ch. 3.4, 5.4–5.6.

---

### Module 03: Sampling, Reconstruction & Analog-to-Digital Conversion
The bridge between physical continuous-time signals and discrete digital processing. Explores the Nyquist-Shannon sampling theorem, bandlimited sinc interpolation, practical DACs, and quantization noise models.

* [ ] **[[03.1 - Periodic Sampling and Nyquist-Shannon Theorem|03.1 Periodic Sampling and Nyquist-Shannon Theorem]]**
  * Uniform periodic sampling model $x[n] = x_c(nT)$, sampling frequency $\Omega_s = 2\pi/T$ (rad/s) and $f_s = 1/T$ (Hz).
  * Impulse train modulation and frequency replication: $X_s(j\Omega) = \frac{1}{T} \sum X_c(j(\Omega - k\Omega_s))$.
  * Frequency mapping between continuous $\Omega$ and discrete $\omega$: $\omega = \Omega T$.
  * Nyquist-Shannon Theorem: $\Omega_s > 2\Omega_N$ to prevent irreversible aliasing spectral foldover.
  * *Slide Mapping:* `DSP3.PPT` (Slides 1–26) | *Diagram:* `![[Sampling-And-Reconstruction.excalidraw|800]]` | *Textbook:* O&S Ch. 4.1–4.2.
* [ ] **[[03.2 - Signal Reconstruction and D-C Conversion|03.2 Signal Reconstruction and D-C Conversion]]**
  * Ideal lowpass reconstruction filter $H_r(j\Omega)$ with cutoff $\Omega_c = \pi/T$ and gain $T$.
  * Whittaker-Shannon interpolation formula: $x_r(t) = \sum x[n] \operatorname{sinc}((t - nT)/T)$.
  * Zero-Order Hold (ZOH) physical DAC impulse response $h_0(t)$ and frequency response $H_0(j\Omega)$.
  * High-frequency sinc droop distortion and analog post-equalization filter design.
  * *Slide Mapping:* `DSP3.PPT` (Slides 27–40) | *Textbook:* O&S Ch. 4.3.
* [ ] **[[03.3 - Discrete-Time Processing of Continuous-Time Signals|03.3 Discrete-Time Processing of Continuous-Time Signals]]**
  * Master DSP processing architecture: $x_c(t) \to \text{Anti-Aliasing Filter} \to \text{C/D} \to h[n] \to \text{D/C} \to \text{Reconstruction} \to y_r(t)$.
  * Overall continuous-time equivalent frequency response: $H_{eff}(j\Omega) = H(e^{j\Omega T})$ for $|\Omega| < \pi/T$.
  * Anti-aliasing analog pre-filter specifications.
  * Digital implementations of continuous operations: Ideal digital differentiator, fractional delay.
  * *Slide Mapping:* `DSP3.PPT` (Slides 62–67) | *Diagram:* `![[DSP-System-Model.excalidraw|850]]` | *Textbook:* O&S Ch. 4.4, 4.5.
* [ ] **[[03.4 - Quantization, Coding, and A-D Conversion Noise|03.4 Quantization, Coding, and A-D Conversion Noise]]**
  * A/D conversion components: Sampling + Uniform Amplitude Quantization + Binary Encoding.
  * $B$-bit quantizer step size $\Delta = \frac{2 X_m}{2^B} = X_m 2^{-(B-1)}$; mid-tread vs mid-rise.
  * Bennett's statistical white noise model: $e[n] \sim U(-\Delta/2, \Delta/2)$, noise power $\sigma_e^2 = \frac{\Delta^2}{12}$.
  * Derivation of the classic $6.02\text{ dB/bit}$ rule: $\text{SQNR} = 6.02 B + 1.76\text{ dB}$ for full-scale sinusoids.
  * Oversampling ADC principles and Sigma-Delta ($\Sigma\Delta$) noise shaping.
  * *Slide Mapping:* `DSP3.PPT` (Slides 91–112) | *Textbook:* O&S Ch. 4.8.

---

### Module 04: Multirate Signal Processing & Polyphase Filter Banks
Techniques for changing sampling rates in the digital domain. Covers decimation, interpolation, rational rate conversion, Noble identities, polyphase decomposition, and Quadrature Mirror Filter (QMF) banks.

* [ ] **[[04.1 - Decimation, Downsampling, and Anti-Aliasing|04.1 Decimation, Downsampling, and Anti-Aliasing]]**
  * Downsampler $(\downarrow M)$ operator $x_d[m] = x[mM]$.
  * Frequency stretching and aliasing: $X_d(e^{j\omega}) = \frac{1}{M}\sum_{k=0}^{M-1} X(e^{j(\omega - 2\pi k)/M})$.
  * Digital anti-aliasing decimation filter with cutoff $\omega_c = \pi/M$.
  * *Slide Mapping:* `DSP3.PPT` (Slides 41–51) | *Diagram:* `![[Multirate-Decimation-Interpolation.excalidraw|800]]` | *Textbook:* O&S Ch. 4.6.1, 4.7.
* [ ] **[[04.2 - Upsampling, Interpolation, and Rational Rate Conversion|04.2 Upsampling, Interpolation, and Rational Rate Conversion]]**
  * Upsampler $(\uparrow L)$ operator (zero-insertion) and frequency compression $X_i(e^{j\omega}) = X(e^{j\omega L})$.
  * Elimination of $L-1$ spectral image replicas via lowpass anti-imaging filter (cutoff $\omega_c = \pi/L$, gain $L$).
  * Rational sampling rate conversion by factor $L/M$: cascade $\uparrow L \to$ combined filter $\to \downarrow M$.
  * Combined filter specifications: $\omega_c = \min(\pi/L, \pi/M)$ and passband gain $L$.
  * *Slide Mapping:* `DSP3.PPT` (Slides 52–61, 68–72) | *Textbook:* O&S Ch. 4.6.2, 4.6.3.
* [ ] **[[04.3 - Polyphase Decomposition and Filter Banks|04.3 Polyphase Decomposition and Filter Banks]]**
  * Noble Identities for decimation and interpolation filter shifting.
  * Type-1 and Type-2 polyphase decomposition of FIR filters: $H(z) = \sum_{k=0}^{M-1} z^{-k} E_k(z^M)$.
  * Computationally optimal polyphase decimator and interpolator architectures ($M$-fold savings).
  * Two-channel Quadrature Mirror Filter (QMF) banks: aliasing cancellation and perfect reconstruction.
  * *Slide Mapping:* `DSP3.PPT` (Slides 73–90) | *Textbook:* O&S Ch. 4.7.2–4.7.4.

---

### Module 05: Discrete Fourier Transform & Fast Algorithms
The computational engine of modern DSP. Formulates DFS, DFT, circular convolution, the Cooley-Tukey FFT algorithm, and practical windowing techniques for spectral estimation.

* [ ] **[[05.1 - Discrete Fourier Series and DFT Foundations|05.1 Discrete Fourier Series and DFT Foundations]]**
  * Periodic sequences and Discrete Fourier Series (DFS) expansion.
  * Discrete Fourier Transform (DFT) pair as exact frequency samples of DTFT: $X[k] = X(e^{j\omega})|_{\omega = \frac{2\pi}{N}k}$.
  * Twiddle factor algebra $W_N = e^{-j\frac{2\pi}{N}}$; forward and inverse DFT formulas.
  * Matrix formulation: DFT matrix $\mathbf{F}_N$, unitarity, and Parseval's energy theorem.
  * *Textbook:* O&S Ch. 8.1–8.5.
* [ ] **[[05.2 - DFT Properties and Circular Convolution|05.2 DFT Properties and Circular Convolution]]**
  * Modulo-$N$ arithmetic, circular time/frequency shifting, and Hermitian conjugate symmetry for real signals.
  * Circular convolution definition: $x_1[n] \textcircled{N} x_2[n] \iff X_1[k] X_2[k]$.
  * Circular vs. linear convolution: zero-padding condition $N \ge L + P - 1$ to avoid wrap-around aliasing.
  * Fast block convolution of streaming signals: Overlap-Add (OLA) and Overlap-Save (OLS) methods.
  * *Textbook:* O&S Ch. 8.6–8.7.
* [ ] **[[05.3 - Fast Fourier Transform Algorithms (Radix-2 DIT and DIF)|05.3 Fast Fourier Transform Algorithms (Radix-2 DIT and DIF)]**
  * Computational complexity reduction: $O(N^2) \to O(N \log_2 N)$.
  * Cooley-Tukey Radix-2 Decimation-in-Time (DIT): even/odd sample splitting, butterfly operations.
  * Radix-2 Decimation-in-Frequency (DIF): first/second half sequence splitting.
  * In-place memory computation, bit-reversal indexing, Goertzel single-bin algorithm, Chirp z-Transform (CZT).
  * *Textbook:* O&S Ch. 9.1–9.6.
* [ ] **[[05.4 - Practical Spectral Analysis, Windows, and Leakage|05.4 Practical Spectral Analysis, Windows, and Leakage]]**
  * Finite data windowing and spectral leakage: $V(e^{j\omega}) = \frac{1}{2\pi} X(e^{j\omega}) * W(e^{j\omega})$.
  * Classical window functions: Rectangular, Bartlett, Hann, Hamming, Blackman, and Kaiser window ($\beta$ parameter).
  * Main lobe width (frequency resolution) vs. sidelobe attenuation (dynamic range/leakage) trade-off.
  * Zero-padding in DFT: picket fence effect, dense interpolation vs. true Rayleigh physical resolution limit.
  * *Textbook:* O&S Ch. 10.1–10.2.

---

### Module 06: Digital Filter Design Techniques (IIR & FIR)
Algorithms and methodologies for synthesizing discrete filters meeting strict frequency-domain magnitude and phase specifications.

* [ ] **[[06.1 - Filter Specifications and Classical Analog Prototypes|06.1 Filter Specifications and Classical Analog Prototypes]]**
  * Digital tolerance specifications: passband ripple $\delta_1$ ($A_p$ in dB), stopband ripple $\delta_2$ ($A_s$ in dB), transition band.
  * Classical analog approximation prototypes: Butterworth (maximally flat), Chebyshev Type I (equiripple passband), Chebyshev Type II (equiripple stopband), Elliptic/Cauer (equiripple in both bands, minimal order).
  * *Textbook:* O&S Ch. 7.0–7.1, Appendix B.
* [ ] **[[06.2 - IIR Filter Design (Impulse Invariance and Bilinear Transformation)|06.2 IIR Filter Design (Impulse Invariance and Bilinear Transformation)]]**
  * Impulse Invariance: pole mapping $p_k = e^{s_k T_d}$, aliasing limitation.
  * Bilinear Transformation (BLT): conformal mapping $s = \frac{2}{T_d} \frac{1 - z^{-1}}{1 + z^{-1}}$, stability preservation.
  * Nonlinear frequency warping $\Omega = \frac{2}{T_d} \tan(\omega/2)$ and pre-warping critical cutoff frequencies.
  * Complete digital IIR design workflow from digital specifications to difference equation coefficients.
  * *Textbook:* O&S Ch. 7.2–7.4.
* [ ] **[[06.3 - FIR Filter Design (Windowing and Parks-McClellan)|06.3 FIR Filter Design (Windowing and Parks-McClellan)]]**
  * Generalized linear phase conditions, 4 types of linear-phase FIR filters, and zero placement constraints.
  * Window method for FIR design: truncating ideal sinc impulse response, Kaiser empirical design formulas for order $M$ and $\beta$.
  * Optimal equiripple FIR filter design: Chebyshev approximation criterion, Alternation Theorem, Parks-McClellan / Remez exchange algorithm.
  * Comprehensive trade-off comparison: FIR (unconditional stability, linear phase) vs. IIR (minimal order, lower delay).
  * *Textbook:* O&S Ch. 7.5–7.8.
* [ ] **[[06.4 - Filter Realization Structures and Quantization Effects|06.4 Filter Realization Structures and Quantization Effects]]**
  * Signal Flow Graphs (SFG) and transposition theorem (Tellegen's theorem).
  * Realization architectures: Direct Form I, Direct Form II (canonical), Transposed Direct Form II, Cascade of Second-Order Sections (SOS), Parallel form.
  * Finite wordlength effects in hardware: coefficient quantization and pole movement, arithmetic roundoff noise, overflow limit cycles.
  * Superior numerical stability of Cascade SOS over high-order direct forms.
  * *Textbook:* O&S Ch. 6.1–6.9.

---

### Module 07: Time-Frequency Analysis & Audio AI Representations
Extends DSP to non-stationary audio and speech signals. Details short-time transforms, spectrograms, psychoacoustic representations, and the input pipelines of modern AI architectures.

* [ ] **[[07.1 - Short-Time Fourier Transform and Spectrograms|07.1 Short-Time Fourier Transform and Spectrograms]]**
  * Non-stationary signals (speech, audio, biomedical) and limitations of standard Fourier transforms.
  * Continuous-frequency and discrete-sampled STFT: $X[k, l] = \sum x[l R + m] w[m] e^{-j\frac{2\pi}{N} k m}$.
  * Spectrogram representation: $S[k, l] = |X[k, l]|^2$ on a decibel scale.
  * Heisenberg-Gabor Uncertainty Principle: $\Delta t \cdot \Delta \omega \ge 1/2$.
  * Narrowband (pitch harmonics) vs. Wideband (glottal pulses, formants) spectrograms; Constant-Overlap-Add (COLA) invertibility.
  * *Textbook:* O&S Ch. 10.3, Rabiner & Schafer Ch. 6.
* [ ] **[[07.2 - Auditory Representations and Mel-Scale Filterbanks|07.2 Auditory Representations and Mel-Scale Filterbanks]]**
  * Psychoacoustics and cochlear tonotopic frequency analysis (Stevens Mel pitch scale: $m = 2595 \log_{10}(1 + f/700)$).
  * Triangular Mel filterbank construction (dense linear spacing below 1 kHz, logarithmic spacing above 1 kHz).
  * Log-Mel Spectrogram extraction pipeline: Pre-emphasis $\to$ Framing $\to$ Windowing $\to$ FFT $\to$ Mel matrix multiplication $\to$ Logarithmic compression.
  * *Textbook:* Rabiner & Schafer Ch. 3 & 4.
* [ ] **[[07.3 - MFCCs, Audio Feature Extraction, and AI Applications|07.3 MFCCs, Audio Feature Extraction, and AI Applications]]**
  * Mel-Frequency Cepstral Coefficients (MFCC): Discrete Cosine Transform (DCT-II) applied to log-mel energies.
  * Cepstral domain ("quefrency") analysis: homomorphic separation of vocal tract envelope from glottal excitation.
  * Cepstral Mean Subtraction (CMS) for acoustic channel invariance; Delta ($\Delta$) and Delta-Delta ($\Delta\Delta$) temporal dynamic features.
  * Audio AI representations: OpenAI Whisper, Wav2Vec 2.0, Conformer ASR, and Audio Spectrogram Transformers (AST).
  * *Textbook:* Huang & Acero Ch. 6, Oppenheim Ch. 13.

---

### Module 08: Parametric Signal Modeling, 2D Signals & Modern Topics
Advanced statistical and parametric modeling of random processes, fast algorithms, 2D image processing, and deep learning neural DSP layers.

* [ ] **[[08.1 - Parametric Spectral Estimation and Autoregressive Models|08.1 Parametric Spectral Estimation and Autoregressive Models]]**
  * Non-parametric spectral estimation (Periodogram variance, Welch's averaged overlapped method).
  * Parametric rational modeling: Autoregressive AR($p$), Moving Average MA($q$), ARMA($p, q$).
  * Forward linear prediction: $\hat{x}[n] = -\sum a_k x[n-k]$, prediction error $e[n]$, all-pole spectrum $P_{AR}(\omega) = \frac{\sigma_e^2}{|A(e^{j\omega})|^2}$.
  * Orthogonality Principle in linear estimation: $\mathbb{E}[e[n] x^*[n-m]] = 0$.
  * Derivation of the Yule-Walker normal equations: $\mathbf{R}_{xx} \mathbf{a} = -\mathbf{r}_{xx}$.
  * *Textbook:* O&S Ch. 11.1–11.4, Hayes Ch. 8.
* [ ] **[[08.2 - Levinson-Durbin Recursion and Lattice Filters|08.2 Levinson-Durbin Recursion and Lattice Filters]]**
  * Fast $O(p^2)$ Levinson-Durbin recursive algorithm for symmetric Toeplitz systems.
  * Reflection coefficients (PARCOR) $k_m$ and recursive error energy decay $E^{(m)} = E^{(m-1)}(1 - |k_m|^2)$.
  * Modular lattice filter realizations of forward and backward prediction error filters.
  * Direct Stability Theorem: All-pole synthesis filter is stable $\iff |k_m| < 1$ for all stages $m=1,\dots,p$.
  * Linear Predictive Coding (LPC) in speech communications and neural vocoders (LPCNet).
  * *Textbook:* O&S Ch. 11.5–11.7.
* [ ] **[[08.3 - 2D Signals, Wavelets, and Deep Learning Connections|08.3 2D Signals, Wavelets, and Deep Learning Connections]]**
  * 2D discrete sequences, 2D convolution, separable 2D filters, 2D Discrete-Time Fourier Transform.
  * 2D Discrete Cosine Transform (DCT) and standard JPEG image compression baseline.
  * Multiresolution Analysis (MRA) and Discrete Wavelet Transform (DWT): iterated QMF filter banks.
  * Modern Deep Learning & DSP bridges: CNN layers as learned FIR filter banks, pooling as decimation, Anti-Aliased CNNs (BlurPool), and PyTorch differentiable signal processing (`torchaudio`, `torch.signal`).
  * *Slide Mapping:* `DSP1.ppt` (Slides 79–90) | *Textbook:* O&S Ch. 2, Mallat Ch. 7, Goodfellow et al.
