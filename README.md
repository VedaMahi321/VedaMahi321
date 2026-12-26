# Veda Prakash Mohanarangan

Signal processing and wireless engineer. I work on radar sensing, the wireless physical layer and
integrated sensing and communication (ISAC), and I like taking an idea from the derivation to code,
to hardware, to a road test. Every public repo here checks itself: tests, derivations checked
numerically, or bit-exact comparisons run on each push.

## From the basics to now

| Level | Area | What I built | Where |
|---|---|---|---|
| 1 | Embedded basics | Arduino and IoT projects in my B.E.: saline-level monitor, greenhouse controller, IoT 3D printer | B.E. projects |
| 1b | Firmware building blocks | C11 lock-free SPSC ring buffer, CRCs in the Rocksoft model (11 presets against published check values, burst-error detection), Q15/Q31 fixed point within 0.5 LSB, debouncer, COBS framing, PID with anti-windup; run under AddressSanitizer and ThreadSanitizer, cross-checked against independent Python and MATLAB models | [embedded-fundamentals](https://github.com/VedaMahi321/embedded-fundamentals) |
| 2 | Sensors and instrumentation | Geiger-Müller radiation meter; CanSat-style satellite prototype for atmospheric data | B.E. projects |
| 3 | Flight hardware | GPS trail tracker on a MultiWii flight controller | B.E. project |
| 4 | Biosignals | EEG-controlled prosthetic hand, Tamil Nadu SIP 2022 finalist | SIP 2022 |
| 5 | Hyperspectral imaging | Band selection for camouflaged-target detection: Fisher criterion, Jeffries-Matusita distance, greedy and multiobjective selection, with a MATLAB GUI | [SpectralSentinel](https://github.com/VedaMahi321/SpectralSentinel) |
| 5b | Computer vision geometry | Pinhole camera, normalised DLT homography, Zhang calibration, 8-point fundamental matrix, essential-matrix pose with cheirality, triangulation and RANSAC, each recovered against ground truth in Python and base MATLAB | [computer-vision-from-scratch](https://github.com/VedaMahi321/computer-vision-from-scratch) |
| 5c | Machine learning foundations | Least squares, logistic regression reaching the Bayes error, MLP backpropagation and convolution gradients checked by finite differences, k-means, PCA, in Python and base MATLAB | [ml-from-scratch](https://github.com/VedaMahi321/ml-from-scratch) |
| 6 | DSP foundations | 17 topics from sampling and the FFT to CFAR, MUSIC, OFDM, Kalman, LMS/RLS and the CRLB, in Python and MATLAB, each with numeric checks | [signal-processing-from-scratch](https://github.com/VedaMahi321/signal-processing-from-scratch) |
| 7 | DSP in hardware | FIR, pipelined CORDIC and NCO in Verilog, bit-exact against Python models, placed and routed on an Artix-7 | [verilog-dsp-cores](https://github.com/VedaMahi321/verilog-dsp-cores) |
| 8 | Radar signal processing | 77 GHz TDM-MIMO FMCW chain: ADC cube, range-Doppler, 2-D CFAR, angle with motion compensation, Kalman tracking | [fmcw-radar-pipeline](https://github.com/VedaMahi321/fmcw-radar-pipeline) |
| 8b | Radar perception models | Micro-Doppler simulator for walker, vehicle and rotor targets, checked against 2v/λ, 2ωR/λ and gait cadence, with a feature classifier scored on held-out targets against SNR; point-cloud classifier for car, cyclist and pedestrian checked against the radar equation and R² / R³ noise laws (simulation only) | [perception-model-designs](https://github.com/VedaMahi321/perception-model-designs) |
| 9 | Wireless physical layer | OFDM link: Schmidl-Cox timing and frequency-offset correction, pilot channel estimation, ZF/MMSE equalisation; BER matches theory in AWGN and Rayleigh fading | [ofdm-transceiver](https://github.com/VedaMahi321/ofdm-transceiver) |
| 10 | Software-defined radio | Vehicle-to-vehicle data link between two ADALM-PLUTO radios: DBPSK, Barker-13 sync, CRC-32, frequency-offset correction | [pluto-v2v-link](https://github.com/VedaMahi321/pluto-v2v-link) |
| 11 | System simulation | City-scale study on a real Mangaluru map: forward radar alone vs radar plus C-V2X sidelink, with a MAC-layer model | [mangaluru-v2x-sim](https://github.com/VedaMahi321/mangaluru-v2x-sim) |
| 12 | Field system | Radar-camera warning system for motorcycles: TI 77 GHz radar, camera, Raspberry Pi 5 on a Royal Enfield Himalayan; more than ten road sessions including highway and night; warning only (SAE Level 0). Shown at India Mobile Congress 2026 (IMC Premier, Top 108) | code not public |
| 13 | Theory, proved and checked | CFAR false-alarm laws, Swerling detection, Cramér-Rao bounds for range, Doppler and angle, EKF consistency (NEES/NIS), water-filling and MIMO capacity, ARQ, Erlang B: each derived, then checked against simulation | [derivations-verified](https://github.com/VedaMahi321/derivations-verified) |
| 14a | Networking | Subnetting and VLSM, longest-prefix match, OSPF shortest-path with equal-cost paths, spanning-tree port roles, ACL evaluation (CCNA topics as tested code) | [networking-fundamentals](https://github.com/VedaMahi321/networking-fundamentals) |
| 14b | 5G core | 5G-AKA authentication (MILENAGE checked against 3GPP test vectors, RES\* and key chain), NRF registration and discovery, CAPIF API exposure (AEF, invoker, authorisation) | [5g-core-sba-sim](https://github.com/VedaMahi321/5g-core-sba-sim) |
| 14c | Antennas | 28 GHz inset-fed microstrip patch: cavity-model design checked against Balanis, 1xN array steering, grating-lobe and scan-loss model; HFSS match of -31 dB at 28.02 GHz; periodic-stub tile simulated in openEMS with closed-form, mesh and port checks | [mmwave-patch-antenna-28ghz](https://github.com/VedaMahi321/mmwave-patch-antenna-28ghz) |
| 14d | 6G ISAC system | End-to-end network sensing on the NVIDIA Aerial ISAC SDK: SRS from unsynchronised UEs to range-Doppler, bistatic positions, Kalman tracking, fusion with a null test, sensing-aided beams and blockage prediction, privacy-controlled core exposure (simulation, scored against truth) | [senseloop](https://github.com/VedaMahi321/senseloop) |
| 14e | Radar host tools | Python host library for TI mmWave boards: frame and TLV parsing from public TI documents, stream resync, record and replay, CLI control tested against a simulated board, textbook EKF/GNN tracker with NEES/NIS checks | [mmw-host](https://github.com/VedaMahi321/mmw-host) |

**Now working on:** radar perception quality as a base for sensing applications, and 6G integrated sensing and communication.

## Roadmap to level 100

Each level gets its own repository with derivations, code and tests, built in this order. Levels in between are skipped on purpose:
each step below is a real jump in depth, not a rename of the one before.

| Level | Area | What it will contain | Status |
|---|---|---|---|
| 15 | Spectral estimation | Periodogram, Welch, Blackman-Tukey, AR (Yule-Walker, Burg), Capon; bias and variance derived and measured | done: [spectral-estimation](https://github.com/VedaMahi321/spectral-estimation) |
| 20 | Array processing | MVDR and LCMV beamforming, MUSIC, root-MUSIC, ESPRIT, compared against the Cramér-Rao bound | done: [array-processing](https://github.com/VedaMahi321/array-processing) |
| 25 | Channel coding | Hamming, convolutional codes with Viterbi, LDPC with belief propagation; BER against union and Shannon bounds | done: [channel-coding](https://github.com/VedaMahi321/channel-coding) |
| 30 | Synchronisation | Carrier frequency ML at the Cramér-Rao bound, second-order PLL and Costas loop, Gardner and Oerder-Meyr timing, m-sequence frame sync with a set false-alarm rate | done: [synchronisation](https://github.com/VedaMahi321/synchronisation) |
| 35 | MIMO detection | ZF, MMSE, SIC and sphere decoding; diversity order derived and measured | done: [mimo-detection](https://github.com/VedaMahi321/mimo-detection) |
| 40 | Radar waveforms | Ambiguity function, LFM, Barker and polyphase codes, pulse compression, range-Doppler coupling | done: [radar-waveforms](https://github.com/VedaMahi321/radar-waveforms) |
| 45 | Radar imaging | Stripmap SAR: range compression, range-Doppler algorithm with RCMC and backprojection; range and azimuth resolution within 1% of theory, PSLR −13.26 dB, RDA matches backprojection | [sar-imaging](https://github.com/VedaMahi321/sar-imaging) (done) |
| 50 | Multi-target tracking | Kalman (NEES/NIS), alpha-beta closed form, Hungarian, GOSPA, PDAF and JPDA checked against brute force and hand cases; JPDA vs GNN on crossing targets in clutter | [multi-target-tracking](https://github.com/VedaMahi321/multi-target-tracking) (done; PHD filter still to come) |
| 55 | Nonlinear filtering | EKF, UKF and bootstrap particle filter: UKF = KF on linear models, unscented vs linearised polar moments against the closed form, PF converging to the Kalman mean as 1/sqrt(N), NEES on range-bearing tracking, posterior Cramér-Rao bound (= Kalman covariance on a linear model; every filter stays above it) | [nonlinear-filtering](https://github.com/VedaMahi321/nonlinear-filtering) (done) |
| 60 | Massive MIMO | Channel hardening, favourable propagation, MR/ZF rate bounds against Monte Carlo, pilot-contamination SINR and its ceiling | [massive-mimo](https://github.com/VedaMahi321/massive-mimo) (done; beam training still to come) |
| 65 | Waveforms under Doppler | OFDM inter-carrier interference analysis, OTFS, delay-Doppler channel estimation | planned |
| 70 | MAC and scheduling | ALOHA and CSMA throughput proofs, proportional-fair scheduling, HARQ with soft combining | planned |
| 75 | Networks and core | Jackson queueing networks, TCP throughput model; 5G core procedures and routing started early (levels 14a-14b) | partly done: [5g-core-sba-sim](https://github.com/VedaMahi321/5g-core-sba-sim), [networking-fundamentals](https://github.com/VedaMahi321/networking-fundamentals) |
| 80 | Sparse recovery | Welch bound, OMP under the coherence guarantee, basis pursuit (ADMM) against exact search, LASSO by ISTA/FISTA with KKT checks, recovery rate against sparsity | [sparse-recovery](https://github.com/VedaMahi321/sparse-recovery) (done; sparse radar imaging still to come) |
| 85 | Learning for signals | Blind modulation classifier (cumulant features + own MLP with checked backprop) against the maximum-likelihood rule; cumulants against the published table | [modulation-classification](https://github.com/VedaMahi321/modulation-classification) (done; deep unfolding / LISTA still to come) |
| 90 | DSP hardware | CIC decimator in Verilog (bit-exact, equals the ideal moving-sum cascade, 25-bit Hogenauer registers, ~232 MHz on Artix-7) and half-band design checks | [verilog-dsp-cores](https://github.com/VedaMahi321/verilog-dsp-cores) (done; half-band RTL still to come) |
| 95 | Over-the-air measurement | Open measurement scripts and data for SDR links: channel, CFO and noise statistics | planned |
| 100 | Sensing and communication | Reproducing published integrated sensing and communication results from the open literature, end to end | planned |

## Education

M.Tech, Signal Processing and Machine Learning, NITK Surathkal (2025 to 2027) · B.E., Anna University

## Tools

Python (NumPy, SciPy, pytest) · MATLAB (5G, Radar, Automated Driving toolboxes) · Verilog · Vivado · Icarus · Ansys HFSS ·
ADALM-PLUTO / pyadi-iio · TI mmWave (IWR1843, AWRL1432) · Raspberry Pi · Linux · LaTeX · Git and GitHub Actions

## Contact

[LinkedIn](https://www.linkedin.com/in/veda-prakash-mohanarangan/) · [Portfolio](https://vedamahi321.wixsite.com/my-site-16)
