# dual-band-differential-calibration-eeg
/README.md /whitepaper    DBDC_EEG_Whitepaper.md    DBDC_EEG_Whitepaper.pdf /diagrams    system_architecture.png    dual_band_calibration_flow.svg /LICENSE /CITATION.cff
# Dual-Band Differential Calibration EEG

**Drift-Resistant, Extended-Bandwidth EEG for Closed-Loop Neurostimulation**

This repository contains the open-source technical white paper describing the
**Dual-Band Differential Calibration (DBDC)** architecture for high-density EEG
systems capable of long-duration, drift-resistant neural recording and
closed-loop therapeutic stimulation.

## Why this matters
Conventional EEG systems drift over time due to DC offset, gain instability, and
electrode impedance changes. This limits long-term monitoring and makes adaptive
neurostimulation unreliable.

DBDC solves this by:
- Splitting each channel into **two parallel bands**
- Continuously cross-calibrating them in the overlap region
- Applying real-time correction without stopping acquisition

The result:  
**0.01–100 Hz bandwidth, >100× drift rejection, +20 dB effective dynamic range, and closed-loop therapy readiness.**

## Architecture Overview
- **8 Monitoring Channels**  
  Dual-band EEG (0.01–100 Hz) with differential self-calibration
- **8 Therapy Channels**  
  Adaptive stimulation (tDCS/tACS) with real-time neural verification

## Clinical Applications
- Parkinson’s disease (adaptive beta suppression)
- Depression (alpha asymmetry + SCP modulation)
- Epilepsy (pre-ictal infraslow detection and intervention)

## Status
This work is released as an **open technical gift** to the research and medical
device community.  
No patents. No gatekeeping. Just better tools for the nervous system.

## License
MIT License. Use freely. Improve boldly. Attribute kindly.
