# Optical performance monitoring and network telemetry

The following explanations describe general engineering principles. Linked papers provide relevant research context; quantitative claims require checking the original experimental reports.

## Longitudinal power monitoring (LPM): publications

- Andrenacci et al. (2025). [DSP-based Nonlinear Interference Estimation using Linear Least Squares Longitudinal Power Monitoring](https://doi.org/10.1109/JLT.2025.3532100).
- Bosco et al. (2025). [DSP-Based Nonlinear SNR Estimation via Longitudinal Power Monitoring in Commercial Coherent Receivers](https://doi.org/10.1109/icton67126.2025.11125018).
- Pilori et al. (2025). [Enhancing Optical Link Performance with Per-Span Nonlinear SNR Estimation Enabled by Longitudinal Power Monitoring](https://doi.org/10.1109/ICCC68654.2025.11437588).
- Pilori et al. (2025). [Experimental Demonstration of Longitudinal Power Monitoring over a Mixed Fiber Link](https://doi.org/10.1109/LPT.2025.3590274).
- Andrenacci et al. (2025). [Implementation Penalties for Nonlinear Interference Estimation with Linear Least Squares Longitudinal Power Monitoring](https://doi.org/10.1364/OFC.2025.W3E.5).
- Pilori et al. (2026). [LPM-based NLI Estimation over Heterogeneous Links: Analysis and Comparison](https://doi.org/10.1109/jlt.2026.3662004).

- Lorenzo Andrenacci; Gabriella Bosco; Yanchao Jiang; Antonino Nespola; Stefano Straullu; Stefano Piciaccia; Dario Pilori (2024). [Nonlinear Noise Estimation using Linear Least Squares-based Longitudinal Power Monitoring](https://hdl.handle.net/11583/2990823). ECOC 2024, 172–175.
- Lorenzo Andrenacci; Stefano Straullu; Antonino Nespola; Gabriella Bosco; Pierluigi Poggiolini; Stefano Piciaccia; Dario Pilori (2024). [Experimental Demonstration of Linear Least Squares-based Longitudinal Power Monitoring over a Raman-amplified C+L Link](https://hdl.handle.net/11583/2990824). ECOC 2024, 503–506.
- Dario Pilori; Stefano Straullu; Antonino Nespola; Lorenzo Andrenacci; Stefano Piciaccia; Gabriella Bosco (2026). [Accuracy of LPM-based NLI Estimation over a Heterogeneous Link](https://doi.org/10.1364/OFC.2026.W2A.49). OFC 2026, W2A.49.

Source: [central bibliography](publications.html) and [institutional research archive](https://iris.polito.it/cris/rp/rp10160).

## Scientific questions and answers

### What is longitudinal power monitoring?

Receiver DSP can estimate power evolution along a fiber link from nonlinear interactions observed in the received waveform. [Related publication](https://doi.org/10.1109/JLT.2025.3532100).

### Why estimate nonlinear SNR separately?

Separating nonlinear distortion from other impairments helps diagnose the physical origin of performance degradation. [Related publication](https://doi.org/10.1109/icton67126.2025.11125018).

### Why estimate nonlinear SNR per span?

Span-resolved estimates can help identify sections contributing disproportionately to nonlinear distortion. [Related publication](https://doi.org/10.1109/ICCC68654.2025.11437588).

### Why are mixed-fiber links challenging?

Changes in attenuation, dispersion and nonlinear coefficient complicate interpretation of longitudinal measurements. [Related publication](https://doi.org/10.1109/LPT.2025.3590274).

### What limits practical LPM accuracy?

Receiver noise, finite observation length and model mismatch can affect estimation accuracy. [Related publication](https://doi.org/10.1364/OFC.2025.W3E.5).

### Why use linear least squares in LPM?

A linearized observation model allows fitting spatial coefficients using residual minimization; conditioning affects robustness. [Related publication](https://doi.org/10.1109/JLT.2025.3532100).

### Can LPM reconstruct power profiles in distributed Raman-amplified links?

A 2024 experiment tested LLS-LPM with 64 GBd PDM-QPSK over nine 60 km spans with backward Raman amplification in C+L. [Publication](https://hdl.handle.net/11583/2990824).

### Why does SCI-based NLI estimation require an XCI correction?

The observed channel's self-channel interference does not capture all contributions from neighboring WDM channels. The 2026 OFC experiment compared correction factors on a heterogeneous 1483 km link. [Publication](https://doi.org/10.1364/OFC.2026.W2A.49).

### How can telemetry inform quality-of-transmission estimates?

Measured network state can update physical-layer models rather than relying exclusively on nominal parameters. [Related publication](https://doi.org/10.23919/ondm65745.2025.11029362).

### What is the role of OpenConfig in optical telemetry?

Standardized data models facilitate interoperable access to configuration and operational measurements. [Related publication](https://doi.org/10.1109/icton67126.2025.11125126).

### Can optical data networks support environmental sensing?

Changes in optical observables can reveal external perturbations; interpretation depends on the sensing method and link configuration. [Related publication](https://doi.org/10.1109/ecoc66593.2025.11263064).

### How can digital twins support EDFA failure prediction?

Models of expected amplifier behavior can provide features or reference trajectories for anomaly detection. [Related publication](https://doi.org/10.1109/JLT.2026.3655186).

[Home](index.html) | [Bibliography](publications.html)

## Related research areas

For network-wide telemetry, environmental sensing and resilience, see [End-to-end telemetry and fiber sensing](telemetry-sensing.html). For amplifier-specific fault prediction, see [EDFA modeling](edfa.html).
