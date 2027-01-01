# Enceloscope

## Project title

**AI Based Multichannel EEG Research Platform Using Conformer Models for Seizure Detection, Sleep Stage Classification, EEG Abnormality Assessment, and Channel Selection Experiments**

## Overview

Enceloscope is an educational research project for analysing multichannel electroencephalogram recordings. The platform will read EEG recordings in EDF format, identify available channels and sampling information, check signal quality, and present model outputs alongside views of the recorded signals.

The project brings EEG signal viewing, task specific model predictions, and channel selection experiments into one application. Its aim is to make the analysis process easier to inspect and compare while supporting experimentation with different channel configurations.

## Project objectives

- Build a workflow for loading and inspecting multichannel EEG recordings
- Study task specific Conformer models for seizure detection, sleep stage classification, and normal versus abnormal EEG classification
- Present model outputs alongside the EEG segments and channels they relate to
- Explore how channel availability and selection affect model performance
- Record model confidence, uncertainty, and signal quality information with analysis results

## Analysis tasks

Task specific Conformer models will be studied for three EEG tasks:

- **Seizure detection:** identify predicted seizure intervals and mark them on the recording timeline
- **Sleep stage classification:** estimate sleep stages across successive time windows
- **EEG abnormality assessment:** classify recordings or selected windows as normal or abnormal

Results are intended for research and learning, not medical diagnosis.

## Features

- Interactive multichannel EEG viewer with channel selection, time scale, sensitivity, low frequency filter, and high frequency filter controls
- Channel specific spectrograms with frequency values and labelled bands including delta, theta, alpha, beta, and gamma
- Scalp and 3D brain template views showing electrode positions and selected signal or model values
- Research experiments comparing performance with all available channels, selected channel groups, and removed channels
- Downloadable analysis report with model results and relevant visualizations
- Model scores, confidence and uncertainty information, and signal quality notes

## Platform workflow

**EDF recording → Read channels and sampling information → Check signal quality and prepare EEG windows → Run the relevant task specific model → Show predictions with EEG, timeline, spectrogram, and spatial views → Compare channel configurations and export an analysis report**

## Dashboard outline

### Dashboard 1: EEG analysis

Load and inspect a recording in the multichannel EEG viewer. Select channels, adjust viewing and filter settings, review spectrograms and spatial views, and inspect task predictions against the recording timeline.

### Dashboard 2: Electrode reference

Browse electrode names and their approximate scalp locations, with concise explanations to help interpret channel labels and the scalp and brain views.

### Dashboard 3: Channel research

Select or remove channels and channel groups, run the supported analysis tasks, and compare results with the all channel baseline. The comparison is intended to help explore how model performance changes with different input channel sets.

## Research approach

Each task will use an appropriate labelled EEG dataset and evaluation method. Test recordings will be separated by patient wherever possible to reduce leakage between training and evaluation data. Channel selection experiments will compare each reduced channel setup against an all channel baseline using consistent data splits and metrics.

The project will document the dataset, preprocessing choices, channel configuration, model version, and evaluation measures used for each experiment so that results can be interpreted and reproduced.

## Expected outputs

For each supported task, the platform is expected to provide the model prediction, relevant time interval or recording level result, confidence or uncertainty information, and signal quality notes. Visual views will help users inspect the EEG and understand which channels and time periods are associated with the displayed output.

The downloadable analysis report will summarize the recording information, analysis results, model details, and relevant visualizations.
