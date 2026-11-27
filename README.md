# Digital Signal Processing (DSP) — Complete Interactive Vault 🎛️

[![Obsidian](https://img.shields.io/badge/Notes-Obsidian-483699?logo=obsidian&logoColor=white)](https://obsidian.md/)
[![LaTeX](https://img.shields.io/badge/Math-LaTeX%20%2F%20MathJax-008080?logo=latex&logoColor=white)](https://www.mathjax.org/)
[![Excalidraw](https://img.shields.io/badge/Diagrams-Excalidraw-orange?logo=excalidraw&logoColor=white)](https://excalidraw.com/)
[![Python](https://img.shields.io/badge/Plots-NumPy%20%26%20SVG-3776AB?logo=python&logoColor=white)](https://numpy.org/)
[![FUM AI](https://img.shields.io/badge/FUM%201405-MSc%20Artificial%20Intelligence-blue)](https://um.ac.ir/)

> **Why this vault exists:** Most DSP textbooks throw infinite summations at you before telling you *why* anyone invented them. Every single note in this repository starts from zero with a **real-world scenario**, asks a **concrete problem**, builds **step-by-step intuition**, unpacks **what every formula *really* means**, analyzes **live plots & Excalidraw diagrams**, and finishes with a **colorful quick-review summary**.

---

## 🎓 Course Logistics & Assessment (FUM — Fall 2026 / 1405)

* **Course:** Digital Signal Processing for MSc Students in Artificial Intelligence
* **Instructor:** Dr. Abedin Vahedian (`vahedian@um.ac.ir`)
* **Course Portal:** `vu.um.ac.ir` (Slides, Literature, Assignments)

| Component | Weight | Notes |
| :--- | :---: | :--- |
| **End-of-Session Exam** | **10 / 20** | Theory, derivations, pole-zero & sampling analysis |
| **Course Project** | **5 / 20** | Practical DSP / AI implementation |
| **Seminar** | **3 / 20** | Topic presentation & case study |
| **Paper Review** | **2 / 20** | Literature review on modern DSP / AI |

---

## 🗺️ Start Your Journey Here

1. **[[Syllabus|📋 Master Syllabus & Interactive To-Do List]]** — Check off lessons as you finish them, mapped slide-by-slide to `DSP1.ppt`, `DSP2.PPT`, `DSP3.PPT`, and Oppenheim & Schafer.
2. **[[Roadmap|🧭 Visual Study Roadmap & 14-Week Plan]]** — Follow the dependency graph from basic sequences all the way to Whisper, Mel-Spectrograms, and Anti-Aliased CNNs.
3. **[[Agents|🤖 AI Tutor Persona]]** — Instructions for collaborating with an AI tutor inside this exact vault.

```
DSP-Course-FUM
├── 01 - Discrete-Time Signals and Systems   (DSP1.ppt Slides 1–90 | O&S Ch. 2)
│   ├── 01.1 - Sequences and Elementary Signals.md
│   ├── 01.2 - Linear Time-Invariant Systems and Properties.md
│   ├── 01.3 - Convolution Summation and Difference Equations.md
│   └── 01.4 - Frequency Response, DTFT and 2D Systems.md
├── 02 - The z-Transform                       (DSP2.PPT Slides 1–39 | O&S Ch. 3 & 5)
│   ├── 02.1 - Definition, Geometric Series, and Region of Convergence.md
│   ├── 02.2 - System Transfer Function, Stability, and Causality.md
│   ├── 02.3 - Inverse z-Transform Techniques.md
│   └── 02.4 - Properties of the z-Transform and Special Systems.md
├── 03 - Sampling and Reconstruction           (DSP3.PPT Slides 1–40, 62–67, 91–112 | O&S Ch. 4)
│   ├── 03.1 - Periodic Sampling and Nyquist-Shannon Theorem.md
│   ├── 03.2 - Signal Reconstruction and D-C Conversion.md
│   ├── 03.3 - Discrete-Time Processing of Continuous-Time Signals.md
│   └── 03.4 - Quantization, Coding, and A-D Conversion Noise.md
├── 04 - Multirate Signal Processing           (DSP3.PPT Slides 41–61, 68–90 | O&S Ch. 4.6–4.7)
│   ├── 04.1 - Decimation, Downsampling, and Anti-Aliasing.md
│   ├── 04.2 - Upsampling, Interpolation, and Rational Rate Conversion.md
│   └── 04.3 - Polyphase Decomposition and Filter Banks.md
├── 05 - Discrete Fourier Transform and FFT    (O&S Ch. 8, 9, 10.1–10.2)
│   ├── 05.1 - Discrete Fourier Series and DFT Foundations.md
│   ├── 05.2 - DFT Properties and Circular Convolution.md
│   ├── 05.3 - Fast Fourier Transform Algorithms (Radix-2 DIT and DIF).md
│   └── 05.4 - Practical Spectral Analysis, Windows, and Leakage.md
├── 06 - Digital Filter Design                 (O&S Ch. 6 & 7)
│   ├── 06.1 - Filter Specifications and Classical Analog Prototypes.md
│   ├── 06.2 - IIR Filter Design (Impulse Invariance and Bilinear Transformation).md
│   ├── 06.3 - FIR Filter Design (Windowing and Parks-McClellan).md
│   └── 06.4 - Filter Realization Structures and Quantization Effects.md
├── 07 - Time-Frequency Analysis and Audio AI  (O&S Ch. 10.3 | Speech & Audio AI)
│   ├── 07.1 - Short-Time Fourier Transform and Spectrograms.md
│   ├── 07.2 - Auditory Representations and Mel-Scale Filterbanks.md
│   └── 07.3 - MFCCs, Audio Feature Extraction, and AI Applications.md
├── 08 - Parametric Modeling and Advanced Topics (O&S Ch. 11 | Wavelets & Deep Learning)
│   ├── 08.1 - Parametric Spectral Estimation and Autoregressive Models.md
│   ├── 08.2 - Levinson-Durbin Recursion and Lattice Filters.md
│   └── 08.3 - 2D Signals, Wavelets, and Deep Learning Connections.md
└── Assets/
    ├── *.excalidraw.md   (4 interactive vector system diagrams)
    └── plots/            (12 annotated SVG plots + 2D FFT image demo)
```

---

## 🧠 How Every Note Is Designed (The Learning Method)

1. **🚗 Scenario First:** Starts with a concrete everyday analogy (walking vs. a car, slicing a loaf of bread, tuning a radio) before any math appears.
2. **❓ Question → Step-by-Step Solution:** Builds each concept by asking *"What breaks if we don't have this?"* and solving it together.
3. **💡 "What Is That Formula *Really*?"**: Every equation is translated into plain English intuition.
4. **📊 Embedded Plots & Excalidraws:** Crisp vector plots in `Assets/plots/` and editable Excalidraw block diagrams in `Assets/` explain *what to look at* in every curve.
5. **🔁 Forward & Backward Reminders:** Each lesson explicitly reminds you of key rules from earlier lectures and previews where you'll need them next.
6. **🌈 Colorful Quick-Review Summary:** Every note ends with a compact, color-coded callout box for 60-second exam revision.

---

## 📐 Mathematical Notation Cheat Sheet

| Symbol | Name | Plain-English Meaning |
| :--- | :--- | :--- |
| $t$ vs. $n$ | Continuous vs. Discrete Time | $t \in \mathbb{R}$ (seconds) vs. $n \in \mathbb{Z}$ (sample counter: $0, 1, 2, \dots$) |
| $\Omega$ vs. $\omega$ | Continuous vs. Digital Frequency | $\Omega$ (rad/s, unbounded) vs. $\omega = \Omega T \in [-\pi, \pi]$ (rad/sample, wraps every $2\pi$) |
| $\delta[n], \; u[n]$ | Unit Impulse & Unit Step | Single spike at $n=0$ (height $1$) and "turn-on switch" ($1$ for $n \ge 0$) |
| $x[n] * h[n]$ | Discrete Convolution | Flip $h$, slide it over $x$, multiply, and sum: $\sum_k x[k] h[n-k]$ |
| $X(e^{j\omega})$ | DTFT | Breaks a discrete signal into continuous frequencies on the unit circle |
| $X(z)$ | $z$-Transform | Generalizes DTFT off the unit circle ($z = r e^{j\omega}$) to tame exploding signals |
| $X[k]$ | DFT / FFT | $N$ evenly spaced frequency snapshots of the DTFT, computed in $O(N \log N)$ |
| $W_N$ | Twiddle Factor | $e^{-j 2\pi / N}$ — one tiny rotation step around the unit circle |
| $\text{SQNR}$ | Signal-to-Quantization-Noise | $6.02 B + 1.76 \text{ dB}$ — every extra ADC bit buys $+6\text{ dB}$ of clarity |

---

## 🎨 Obsidian Plugins & Git Sync

* **Academic Callouts:** Styled via `.obsidian/snippets/academic-callouts.css` (`[!intuition]`, `[!definition]`, `[!theorem]`, `[!example]`, `[!tip]`, `[!warning]`, `[!summary]`).
* **Excalidraw:** Double-click any `![[*.excalidraw]]` diagram to edit it live with MathJax (`$$...$$`).
* **LaTeX Suite:** Instant math shortcuts (`mk` $\to$ `$ $`, `dm` $\to$ `$$ $$`, `@w` $\to$ `\omega`, `@W` $\to$ `\Omega`, `1/2` $\to$ `\frac{1}{2}`).
* **Git Sync:** Use **`Ctrl + P` $\to$ `Git: Backup and sync`** in Obsidian, or run `./sync.sh "Your message"` in terminal. (`Not_Include/` is ignored via `.gitignore`.)

---

## 📚 Primary Textbooks & References

1. **Oppenheim, A. V., & Schafer, R. W.** (2009). *Discrete-Time Signal Processing* (3rd ed.). Prentice Hall / Pearson.
2. **Downey, A. B.** *Digital Signal Processing in Python (ThinkDSP)*, Version 1.1.4 — [Free Online Book](https://greenteapress.com/wp/think-dsp/).
3. **Proakis, J. G., & Manolakis, D. G.** (2007). *Digital Signal Processing* (4th ed.). Pearson.
4. **Rabiner, L. R., & Schafer, R. W.** (2010). *Theory and Applications of Digital Speech Processing*. Prentice Hall.
5. **Mallat, S.** (2008). *A Wavelet Tour of Signal Processing* (3rd ed.). Academic Press.
