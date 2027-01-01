# Enceloscope

## Project title

**Design and Development of an Interactive AI Based Multichannel EEG Research Platform Using Conformer Models for Seizure Detection, Sleep Stage Classification, EEG Abnormality Assessment, and Channel Selection Experiments**

## Overview

Enceloscope is an educational research project for analysing multichannel electroencephalogram recordings. The planned platform will read EEG recordings in EDF format, identify available channels and sampling information, check signal quality, and present model outputs alongside views of the recorded signals.

## Planned analysis tasks

Task specific Conformer models will be studied for three EEG tasks:

- Seizure detection, with predicted intervals marked on the recording timeline
- Sleep stage classification across successive time windows
- Normal versus abnormal EEG classification

Results are intended for research and learning, not medical diagnosis.

## Planned platform features

- Interactive multichannel EEG viewer with channel selection, time scale, sensitivity, low frequency filter, and high frequency filter controls
- Channel specific spectrograms with frequency values and labelled bands including delta, theta, alpha, beta, and gamma
- Scalp and 3D brain template views showing electrode positions and selected signal or model values
- Research experiments comparing performance with all available channels, selected channel groups, and removed channels
- Downloadable analysis report with model results and relevant visualizations
- Model scores, confidence and uncertainty information, and signal quality notes

## Research approach

Each task will use an appropriate labelled EEG dataset and evaluation method. Test recordings will be separated by patient wherever possible. Channel selection experiments will compare each reduced channel setup against an all channel baseline.

## Project status

This repository is at the planning stage. The application, trained models, and real data integrations are not yet included.

## Data and privacy

Do not commit EEG recordings, patient information, or other sensitive data to this public repository. Use research datasets according to their licenses and access conditions.
