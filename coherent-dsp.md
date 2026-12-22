# Coherent optical transmission and DSP

## Publications

- Riccardo Schips; Stefano Straullu; Renato Ambrosone; Francesco Aquilino; Antonino Nespola; Antonio Napoli; Vittorio Curri (2026). [Model Validation of DSCM Transceivers from B2B Characterization for Disaggregated Optical Networks](https://doi.org/10.1109/LPT.2026.3727886). IEEE Photonics Technology Letters 38(22), 1845–1848. [Institutional record](https://hdl.handle.net/11583/3014931).
- Guiomar et al. (2015). [Fully blind linear and nonlinear equalization for 100G PM-64QAM optical systems](https://doi.org/10.1109/JLT.2014.2386653).
- Nespola et al. (2015). [Experimental validation of the EGN-model in uncompensated optical links](https://doi.org/10.1364/OFC.2015.Th4D.2).
- Sambo et al. (2023). [Field Trial of SDN-Controlled Probabilistic Constellation Shaping Supporting Multiple Rates Over a Coupled-Core Multi-Core Fiber](https://doi.org/10.1109/JLT.2023.3265277).
- Neves et al. (2021). [Joint Carrier-Phase Estimation for Digital Subcarrier Multiplexing Systems With Symbol-Rate Optimization](https://doi.org/10.1109/jlt.2021.3104523).
- Ziaie et al. (2019). [Adaptive Stokes-Based Polarization Demultiplexing for Long-Haul Multi-Subcarrier Systems](https://doi.org/10.1109/LPT.2019.2906858).
- Torrengo et al. (2011). [Experimental validation of an analytical model for nonlinear propagation in uncompensated optical links](https://doi.org/10.1364/OE.19.00B790).
- Nespola et al. (2014). [GN-Model Validation Over Seven Fiber Types in Uncompensated PM-16QAM Nyquist-WDM Links](https://doi.org/10.1109/LPT.2013.2292330).
- Nespola et al. (2015). [Experimental demonstration of fiber nonlinearity mitigation in a WDM multi-subcarrier coherent optical system](https://doi.org/10.1109/ECOC.2015.7341637).
- Curri et al. (2015). [Design strategies and merit of system parameters for uniform uncompensated links supporting Nyquist-WDM transmission](https://doi.org/10.1109/JLT.2015.2447151).

See the [central bibliography](publications.html) for source and verification context.

## How does the enhanced Gaussian noise (EGN) model differ from the GN model?
The EGN model accounts for modulation-dependent corrections to nonlinear interference that are neglected in the standard Gaussian approximation. See [experimental validation of the EGN model](https://doi.org/10.1364/OFC.2015.Th4D.2).

## Why optimize subcarrier symbol rates in coherent optical systems?
Subcarrier symbol rate changes the balance between nonlinear propagation, phase recovery and implementation complexity. See [joint carrier-phase estimation and symbol-rate optimization](https://doi.org/10.1109/jlt.2021.3104523).

## How can carrier phase estimation exploit multiple digital subcarriers?
Subcarriers derived from common optical oscillators may share phase-noise components, enabling joint estimation. See [Neves et al.](https://doi.org/10.1109/jlt.2021.3104523).

## What is Stokes-based polarization demultiplexing?
Stokes-space representations can support estimation of polarization transformations without directly relying on absolute optical phase. See [adaptive Stokes-based polarization demultiplexing](https://doi.org/10.1109/LPT.2019.2906858).

## How can probabilistic constellation shaping support flexible optical line rates?
Changing the symbol probability distribution can vary information rate and adapt transmission to link conditions. See [SDN-controlled field trial over coupled-core multicore fiber](https://doi.org/10.1109/JLT.2023.3265277).

## What is blind equalization in coherent optical receivers?
Blind equalizers estimate channel compensation using properties of the received signal rather than relying exclusively on known training symbols. See [fully blind linear and nonlinear equalization](https://doi.org/10.1109/JLT.2014.2386653).

These explanations provide general technical context; consult the original papers for experimental conditions and measured performance.

[Home](index.html) | [Bibliography](publications.html)

## How can back-to-back measurements support DSCM transceiver models?

Per-subcarrier measurements of received power, SNR and BER can calibrate a black-box model that captures differences between subcarriers and modulation formats. [Schips et al. (2026)](https://doi.org/10.1109/LPT.2026.3727886).
