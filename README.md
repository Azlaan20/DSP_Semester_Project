# EEG Filtering and Band Analysis in MATLAB

Digital Signal Processing semester project at NUST College of E&ME (2024), with Bilal Younas Chaudhary and Rana Abdullah Azhar.

> **New in 2026:** [embedded-dsp-engine](https://github.com/Azlaan20/embedded-dsp-engine) is a separate C++ filter library for microcontrollers by Azlaan Ranjha, with a [browser demo](https://azlaan20.github.io/embedded-dsp-engine/). It uses no code or data from this project.

Resting-state EEG is contaminated by power-line interference and drift, and most analyses need the classic frequency bands separately.
This project designs the filters to do both in MATLAB, applies them to recorded EEG channels and checks the result in the time and frequency domains.

![EEG channel and its spectrum before and after the notch filter](docs/notch.webp)

*One channel and its spectrum before and after the notch filter, from the project report.*

## At a glance

| | |
|---|---|
| **Goal** | Remove interference from EEG recordings and separate their frequency bands |
| **My role** | Filter design and most of the code, in a team of three |
| **Result** | Mains interference removed and each band isolated, checked by comparing spectra before and after |
| **What I learned** | Designing MATLAB filters for real, noisy biosignals |
| **Technology stack** | MATLAB, Signal Processing Toolbox |

## What was done

- Loaded a resting-state EEG recording (`825_2_PD_REST.mat`, struct `EEG`) and inspected channels in time and frequency (FFT, PSD).
- Removed 50/60 Hz line noise with a notch filter.
- Designed high-pass, low-pass and band-pass filters for the standard bands:

  | Band | Range |
  |---|---|
  | Delta | 0.5–4 Hz |
  | Theta | 4–7 Hz |
  | Alpha | 8–12 Hz |
  | Sigma | 12–16 Hz |
  | Beta | 13–30 Hz |

- Applied the filters to selected channels and compared spectra before and after to confirm the line noise was removed and each band was isolated.

## Limits

- The filters run forwards and backwards over the whole recording. This works only afterwards, not on a live signal.
- The effect was judged from spectra, without an error figure.

## Files

- `Project.mlx`: MATLAB live script with the full processing chain and plots
- `825_2_PD_REST.mat`: EEG recording used in the project
- The written report is linked from my [portfolio](https://azlaan20.github.io/headstarterai.github.io/projects/eeg-filtering/).

## Run it

Open `Project.mlx` in MATLAB (R2021a or newer, Signal Processing Toolbox) and run all sections.

## Licence

No licence has been chosen, because the coursework has three authors. Please ask before reusing the code.
