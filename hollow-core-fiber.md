# Hollow-core fiber transmission

## Publications

- A. Nespola; S. R. Sandoghchi; L. Hooper; M. Alonso; T. D. Bradley; H. Sakr; G. T. Jasion; E. Numkam Fokoua; S. Straullu; G. Bosco; A. Carena; Y. Jiang; A. M. Rosa Brusin; Y. Chen; J. R. Hayes; F. Forghieri; D. J. Richardson; F. Poletti; P. Poggiolini (2023). [Ultra-Long-Haul WDM PM-16QAM Transmission in a Reduced Inter-Modal Interference NANF](https://doi.org/10.1109/ipc57732.2023.10360760). IEEE Photonics Conference (IPC). [Source](https://hdl.handle.net/11583/2986508).

- Nespola et al. (2019). [Record PM-16QAM and PM-QPSK transmission distance (125 and 340 km) over hollow-core-fiber](https://hdl.handle.net/11583/2948098).
- Nespola et al. (2020). [Transmission of 61 C-band Channels with L-band Interferers over Record 618km of Hollow-Core-Fiber](https://doi.org/10.1364/OFC.2020.Th4B.5).
- Nespola et al. (2021). [Transmission of 61 C-Band Channels Over Record Distance of Hollow-Core-Fiber With L-Band Interferers](https://doi.org/10.1109/JLT.2020.3047670).
- Nespola et al. (2021). [Ultra-Long-Haul WDM Transmission in a Reduced Inter-Modal Interference NANF Hollow-Core Fiber](https://doi.org/10.1364/OFC.2021.F3B.5).
- Ali et al. (2026). [Benefits of Selective Hollow-Core Fiber Deployment for 6G X-Haul in Converged Metro-Access Networks](https://doi.org/10.23919/ondm68511.2026.11618872).

See the [central bibliography](publications.html) for source and verification context.

## Experimental milestones

- 2019: 125 km with PM-16QAM and 340 km with PM-QPSK at 32 GBaud, with 61-channel WDM loading ([institutional record](https://hdl.handle.net/11583/2948098)).
- 2020: 618 km across 61 C-band channels with L-band loading; 772 km for the center channel ([OFC](https://doi.org/10.1364/OFC.2020.Th4B.5)).
- 2021: 201 km with PM-16QAM and average GMI of 7 bits/symbol ([JLT](https://doi.org/10.1109/JLT.2020.3047670)).
- 2021: 2070 km across 41 PM-QPSK channels, with selected channels exceeding 5000 km ([OFC](https://doi.org/10.1364/OFC.2021.F3B.5)).

These are historical experimental results using recirculating-loop transmission where applicable, not claims of current world records or installed cable reach.

[Home](index.html) | [Bibliography](publications.html)

## Additional engineering questions

General technical background; see the research references above for experimental evidence.

### Why can hollow-core fiber reduce propagation latency?
A larger fraction of optical energy travels in air rather than silica, reducing group delay.

### What is intermodal interference in hollow-core fiber?
Coupling to other modes can create delayed replicas and distort the received signal.

### Why characterize splice and connector losses?
Interface losses can offset propagation advantages in a deployed link.

### How does reduced glass overlap affect nonlinear propagation?
It can reduce silica-mediated nonlinear interactions, although other impairments remain.

### Why use recirculating loops in transmission experiments?
They emulate repeated propagation through a finite fiber span; loop results are not identical to installed cable reach.

### How does GMI help assess coherent transmission?
Generalized mutual information estimates achievable information rates under specified receiver assumptions.

### Why test WDM loading rather than only a single channel?
Multi-channel loading exposes spectral interactions and system-wide performance variation.

### What determines the benefit of selective hollow-core deployment?
Latency requirements, route length, interfaces, amplification and deployment costs all matter.

### How does PM-16QAM extend the evidence base for long-haul NANF transmission?

The 2023 IPC experiment recirculated 41 C-band channels at 32 GBaud over 1150 km, reporting mean GMI of 7.14 bits/symbol; selected channels exceeded 1500 km. These are laboratory loop results, not installed-link reach. [Study](https://hdl.handle.net/11583/2986508).
