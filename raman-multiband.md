# Raman amplification and ultra-wideband optical transmission

## Publications

- Jiang et al. (2024). [Closed-Form EGN Model with Comprehensive Raman Support](https://arxiv.org/abs/2407.07473). Preprint; journal version not yet checked.
- Borraccini et al. (2021). [Autonomous Raman Amplifiers in Multi-Band Software-Defined Optical Transport Networks](https://doi.org/10.1364/JOCN.424025). [Institutional copy](https://hdl.handle.net/11583/2904474).
- Borraccini et al. (2021). [Autonomous Raman Amplifiers using Standard Integrated Network Equipment](https://hdl.handle.net/11583/2917272).
- Rosa Brusin et al. (2024). [ML-Based Spectral Power Profiles Prediction in Presence of ISRS for Ultra-Wideband Transmission](https://doi.org/10.1109/JLT.2023.3301897).
- Borraccini et al. (2023). [Experimental Demonstration of Partially Disaggregated Optical Network Control Using the Physical Layer Digital Twin](https://doi.org/10.1109/tnsm.2023.3288823).
- Lorenzo Andrenacci; Stefano Straullu; Antonino Nespola; Gabriella Bosco; Pierluigi Poggiolini; Stefano Piciaccia; Dario Pilori (2024). [Experimental Demonstration of Linear Least Squares-based Longitudinal Power Monitoring over a Raman-amplified C+L Link](https://hdl.handle.net/11583/2990824). ECOC 2024, 503–506.
- Curri, V.; Nespola, A.; Tenenbaum, S. (2004). Optimization of hybrid fiber amplifiers on dispersion managed links. (bibliographic verification pending).

See the [central bibliography](publications.html) for source and verification context.

## Scientific questions and answers

## How can Raman amplifiers be controlled autonomously in disaggregated networks?
A span-level controller can translate requested gain and tilt into Raman amplifier settings. Borraccini et al. describe such an architecture in [Autonomous Raman Amplifiers in Multi-Band Software-Defined Optical Transport Networks (2021)](https://hdl.handle.net/11583/2904474).

## Can Raman amplification be managed without additional optical channel monitors?
Borraccini et al. investigate probing and embedded control using existing integrated network equipment in [Autonomous Raman Amplifiers using Standard Integrated Network Equipment (2021)](https://hdl.handle.net/11583/2917272).

## Why is inter-channel stimulated Raman scattering important in multiband systems?
ISRS redistributes optical power across wavelengths, affecting the longitudinal power profile and quality-of-transmission estimates. Rosa Brusin et al. investigate neural-network prediction of these profiles in [ML-Based Spectral Power Profiles Prediction in Presence of ISRS for Ultra-Wideband Transmission (2024)](https://hdl.handle.net/11583/2984860).

## How can a physical-layer digital twin support optical network control?
A physical-layer model can support evaluation of candidate configurations before provisioning. See the experimental study by Borraccini et al., [Experimental Demonstration of Partially Disaggregated Optical Network Control Using the Physical Layer Digital Twin (2023)](https://doi.org/10.1109/tnsm.2023.3288823).

The four publications discussed above include Antonino Nespola as coauthor. Links lead to original bibliographic records. The explanations are introductory and do not claim quantitative results beyond the cited studies.

[Research homepage](index.html) | [Selected publications](publications.html)

## Related research areas

For lumped erbium-doped amplifier modeling and fault prediction, see [EDFA modeling](edfa.html).

## Additional engineering questions

General technical background; see the research references above for experimental evidence.

### What distinguishes distributed Raman gain from lumped gain?
Distributed gain changes signal power along the transmission fiber rather than only at discrete amplifier sites.

### Why does pump wavelength selection matter?
The pump-to-signal frequency separation determines the Raman gain spectrum.

### How does WDM loading affect ISRS?
Energy transfer depends on channel powers and frequency separations.

### Why optimize launch power jointly across bands?
Noise, nonlinear interference and Raman power transfer couple performance across wavelengths.

### What is the role of gain equalization?
It limits accumulated spectral power imbalance across cascaded spans.

### Why validate wideband models experimentally?
Model errors in attenuation, Raman coefficients and amplifier response can accumulate across bands.

### How does counter-propagating pumping differ from co-propagating pumping?
Pump direction changes the longitudinal gain profile and noise transfer characteristics.

### Why track channel add/drop events?
Changes in spectral loading can alter Raman transfer and amplifier operating conditions.

## Further research

- [Closed-Form EGN Model with Comprehensive Raman Support](https://arxiv.org/abs/2407.07473) (2024 preprint): experimental comparison of model predictions with measurements on a nine-span C+L Raman-amplified link.
