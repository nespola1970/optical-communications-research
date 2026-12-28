# End-to-end optical network telemetry and fiber sensing

## Publications

- Cecilia Clivati; Renato Ambrosone; Davide Calonico; Francesco Carpentieri; Rossella Centonze; Simone Donadello; Aladino Govoni; André Herrero; Marianna Hovsepyan; Filippo Levi; Lucia Margheriti; Antonino Nespola; Federico Notarstefano; Stefano Straullu; Maurizio Vassallo; Emanuele Virgillito; Vittorio Curri (2026). [Seismic monitoring and cable supervision on optical data networks: requirements, challenges, and results](https://doi.org/10.1364/jocn.590258). Journal of Optical Communications and Networking 18(8), C127–C136. [Source](https://opg.optica.org/jocn/virtual_issue.cfm?vid=696).

- A. Kretsis; P. Soumplis; R. Ambrosone; A. Giorgetti; R. Casellas; R. Schips; V. Curri; P. Armingol Robles; O. González de Dios; A. G. Buendía López; E. Fernández; A. Nespola; E. Varvarigos (2026). [Telemetry-Driven Scale-Across over On-Demand Optical Slices in Federated Data Centres](https://doi.org/10.1364/ECEOC.2026.Tu2_Ex15). ECOC, Tu2_Ex15. [Source](https://hdl.handle.net/11583/3018160).

- Ambrosone et al. (2026). [Open-Source Telemetry Plane for Integrating Optical Sensing with Network Orchestration: ML-Aided Alerts for Proactive Restoration](https://doi.org/10.1364/OFC.2026.M3Z.2).
- Ambrosone et al. (2026). [ML-Aided Transponder-Native SOP Sensing for Proactive Restoration in Live Metro Data Center Xchange](https://doi.org/10.1364/eceoc.2026.tu2_ex13). Institutional metadata; DOI resolution not independently checked.
- Kretsis et al. (2026). [Intent-Driven Slicing Across Federated Compute and Optical Transport Networks](https://doi.org/10.1364/ofc.2026.m3z.6).
- Zeb et al. (2026). [AI-driven converged metro-access optical network-as-a-service with point-to-multipoint coherent optics for 6G X-Hauling](https://doi.org/10.1016/j.comnet.2026.112338).
- Ali et al. (2026). [Benefits of Selective Hollow-Core Fiber Deployment for 6G X-Haul in Converged Metro-Access Networks](https://doi.org/10.23919/ondm68511.2026.11618872).
- Ambrosone et al. (2026). [Enabling Real-Time Optical Networks as Distributed Sensors via Open-Source Telemetry Architecture](https://doi.org/10.1364/JOCN.587846).
- Schips et al. (2025). [Control and Telemetry in Optical Multiplex Section Enhanced by OpenConfig Model](https://doi.org/10.1109/icton67126.2025.11125126).
- Ambrosone et al. (2025). [Dynamic Service Provisioning and Control Relying on Time-Varying Telemetry-Driven QoT Digital-Twin](https://doi.org/10.23919/ondm65745.2025.11029362).
- Clivati et al. (2025). [Proactive Sensing of Environmental Events Through Optical Data Networks: a Path to Intelligent Resilience](https://doi.org/10.1109/ecoc66593.2025.11263064).
- Schips et al. (2026). [Enabling Per-Subcarrier Telemetry in DSCM-Based Transceivers within Disaggregated SDN Architectures](https://doi.org/10.1109/icton71309.2026.11704896). [Institutional record](https://hdl.handle.net/11583/3016550).
- Malik et al. (2026). [Machine Learning–Based Detection and Classification of Overlapping Fiber Anomalies](https://doi.org/10.1109/LPT.2026.3678082).
- Riccardo Schips; Stefano Straullu; Renato Ambrosone; Francesco Aquilino; Antonino Nespola; Antonio Napoli; Vittorio Curri (2026). [Model Validation of DSCM Transceivers from B2B Characterization for Disaggregated Optical Networks](https://doi.org/10.1109/LPT.2026.3727886). IEEE Photonics Technology Letters 38(22), 1845–1848. [Institutional record](https://hdl.handle.net/11583/3014931).

See the [central bibliography](publications.html) for source and verification context.

## Research questions

### What is end-to-end optical network telemetry?
Collection and correlation of operational measurements across transceivers, optical line systems and network domains to characterize service performance.

### How can open telemetry support fiber sensing?
Time-series measurements from optical equipment can reveal perturbations affecting the transmission path. Sensitivity, localization and bandwidth depend on the observable and measurement architecture.

### How does telemetry support network resilience?
Monitoring can support detection of abnormal conditions and inform protective actions or service restoration.

### Why collect per-subcarrier telemetry?
Subcarrier-resolved measurements can distinguish impairments affecting individual digital subchannels that aggregate measurements may conceal.

### How does telemetry support a dynamic QoT digital twin?
Operational measurements can update model inputs and enable time-dependent estimates of transmission quality.

### Is end-to-end sensing equivalent to distributed acoustic sensing?
No. End-to-end observables may integrate perturbations along a path, whereas distributed acoustic sensing can provide spatially resolved measurements. Localization requires appropriate additional information or measurement methods.

These explanations provide general engineering context. Consult the original papers for demonstrated capabilities and experimental results.

[Home](index.html) | [Bibliography](publications.html) | [Longitudinal power monitoring](optical-monitoring.html)

## Additional engineering questions

General technical background; see the research references above for experimental evidence.

### Why synchronize telemetry timestamps?
Temporal alignment supports correlation of measurements from different devices.

### How does sampling rate affect event detection?
Sampling and filtering limit the temporal features that can be resolved.

### What is state-of-polarization sensing?
Changes in received polarization can indicate perturbations of the optical path.

### Why establish a normal-operation baseline?
A baseline helps distinguish unusual observations from routine variability.

### How can network topology help interpret sensing events?
Shared routes and correlated observations can constrain possible event locations.

### Why distinguish detection from localization?
Recognizing an event does not establish where along the fiber it occurred.

### What role do open data models play in telemetry?
They provide common representations for configuration and operational measurements.

### How should proactive restoration be evaluated?
Assess detection delay, false alarms, service impact and restoration success under representative conditions.

### How can streaming telemetry be connected to proactive restoration?
The [OFC 2026 demonstration](https://doi.org/10.1364/OFC.2026.M3Z.2) combines polarization sensing, streamed measurements and machine-learning alerts with network orchestration. Evaluate the alert-to-action latency separately from classifier accuracy.

### How can compute telemetry drive optical slice adaptation?

The ECOC 2026 demonstration used analytics to anticipate SLA pressure during distributed workloads and trigger QoT-validated changes to optical slices on a multivendor testbed. [Study](https://doi.org/10.1364/ECEOC.2026.Tu2_Ex15).
