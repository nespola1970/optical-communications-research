# VCSEL and multimode fiber datacenter interconnects

General engineering background with related research references. Numerical examples are calculations, not claims of measured paper results.

## Publications

- F. Aquilino; A. Nespola; A. M. Rosa Brusin; F. Forghieri; A. Carena (2024). [Experimental demonstration of variable rate SWDM VCSEL-MMF systems for 400Gb links](https://doi.org/10.1109/ipc60965.2024.10799561). IEEE Photonics Conference (IPC). [Source](https://hdl.handle.net/11583/2997197).

- Rosa Brusin et al. (2026). [High-Speed Intra-Datacenter Connections Based on VCSEL-MMF Links: Advances and Solutions](https://doi.org/10.1364/SPPCOM.2026.SpTu1H.2).
- Rosa Brusin et al. (2025). [Challenges and Solutions for High-Speed Intra-Datacenter Connections Based on VCSEL-MMF Links](https://doi.org/10.1109/optima67660.2025.11380308).
- Rosa Brusin et al. (2025). [DMT vs PAM: an Experimental Comparison over VCSEL-MMF Links for Intra-Datacenter Connections](https://doi.org/10.1109/ECOC66593.2025.11263289).
- Rosa Brusin et al. (2025). [Performance analysis of 200G transceivers for next-generation intra-datacenter VCSEL-MMF links](https://doi.org/10.1364/oe.565296).

See the [central bibliography](publications.html) for source and verification context.

## Why use VCSELs for short-reach optical interconnects?

Direct modulation and array integration can simplify short-reach transmitters. Bandwidth, thermal behavior and coupling remain design constraints. [Related research](https://doi.org/10.1109/optima67660.2025.11380308).

## What limits the bandwidth of VCSEL-MMF links?

Laser modulation response, modal dispersion and receiver bandwidth jointly shape the electrical channel. [Related research](https://doi.org/10.1364/oe.565296).

## What is the gross bit rate of 100 GBd PAM4?

Four amplitude levels encode two bits per symbol, yielding 200 Gb/s before overhead. [Related research](https://doi.org/10.1364/oe.565296).

## How does DMT allocate bits across frequency?

DMT uses parallel subchannels and can assign modulation orders according to their estimated SNR. [Related research](https://doi.org/10.1109/ECOC66593.2025.11263289).

## Why compare PAM and DMT at equal net throughput?

Different overheads and implementation requirements can otherwise obscure meaningful performance comparisons. [Related research](https://doi.org/10.1109/ECOC66593.2025.11263289).

## How does equalization help bandwidth-limited links?

Equalization compensates intersymbol interference but may enhance noise or require additional complexity. [Related research](https://doi.org/10.1364/oe.565296).

## Why characterize the back-to-back channel?

A back-to-back reference helps distinguish transceiver limitations from additional fiber-induced penalties. [Related research](https://doi.org/10.1364/oe.565296).

## Why is multimode launch conditioning relevant?

The excited mode distribution influences modal dispersion and received power. [Related research](https://doi.org/10.1109/optima67660.2025.11380308).

[Home](index.html) | [Bibliography](publications.html)

## Related research areas

For photodetector device physics, see [Photodetectors and MEMS](photonic-devices.html). For polymer fiber links, see [Polymer optical fibers](polymer-fiber.html).

## Additional engineering questions

General technical background; see the research references above for experimental evidence.

### How does VCSEL bias affect modulation bandwidth?
Bias changes carrier and photon dynamics as well as heating; optimize it jointly with modulation swing.

### Why measure transmitter frequency response?
It reveals bandwidth roll-off and resonances that determine equalizer requirements.

### What is the role of extinction ratio in PAM4?
It affects level separation and optical modulation amplitude, alongside noise and linearity.

### How does receiver noise affect PAM4 sensitivity?
Noise broadens level distributions and increases threshold-crossing errors.

### Why compare different multimode fiber lengths?
Length-dependent modal dispersion can distinguish fiber penalties from transceiver limitations.

### How does clipping affect DMT?
Clipping reduces peak excursions but introduces distortion; the optimum depends on noise and available swing.

### Why report FEC overhead?
Gross line rate alone does not establish usable throughput.

### How can temperature affect VCSEL links?
Temperature changes laser efficiency, wavelength and modulation response.

## Published 200G study

The [2025 Optics Express study](https://doi.org/10.1364/OE.565296) evaluated modulation and equalization requirements across a set of OM3 and OM4 fibers. Under its study conditions, the reported reach across SWDM wavelengths was 20 m for OM3 and 30 m for OM4; these are not universal deployment limits.

## Recent research overview

- Rosa Brusin et al. (2026). [High-Speed Intra-Datacenter Connections Based on VCSEL-MMF Links: Advances and Solutions](https://doi.org/10.1364/SPPCOM.2026.SpTu1H.2). The conference contribution discusses approaches to increasing VCSEL-MMF link capacity for datacenter applications; its abstract does not establish a new numerical reach record.

### How should wavelength-dependent modal bandwidth be assessed in SWDM links?
Compare the channel response and achievable error rate at each wavelength under consistent launch and receiver conditions; a single-wavelength measurement does not establish the performance of all lanes.

### Can wavelength-dependent rate adaptation improve SWDM reach?

The IPC 2024 experiment reported aggregate 400 Gb/s over up to 125 m of OM4 using variable rates and MLSE processing. The result is specific to the tested configuration. [Study](https://hdl.handle.net/11583/2997197).
