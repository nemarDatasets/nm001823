[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001823-blue)](https://doi.org/10.82901/nemar.nm001823)

# Data for ‘The interplay of computational complexity and memory load during quantifier verification’

This BIDS dataset contains the raw, continuous BrainVision EEG recordings from 48 participants in the picture–sentence verification experiment. During the `quantifier` task, participants remembered two or four digits while judging whether a sentence described a picture. The event table below identifies the word, quantifier class and memory load for each stimulus marker.

## Recording scope

The conversion covers the 48 recordings from `EEG.zip`, one per participant. The source documentation uses SM for “subject + memory” and says that participants excluded from analysis are absent from the deposit. The other 27 files in the source release comprise documentation, behavioural data, derived measures and analysis scripts. They remain available from DataverseNO.

Each participant directory contains a BrainVision signal file (`.eeg`), header (`.vhdr`), markers (`.vmrk`), EEG sidecar, channel and event tables, event definitions and a scan table. Across all recordings there are 27,648 stimulus markers and approximately 63.59 hours of EEG. The NeuralReport summary in `derivatives/neuralreport/` describes the recording inventory and timeline checks.

## Acquisition

The researchers used a Brain Products actiCAP system with 32 electrodes and a left mastoid reference. Acquisition and stored sampling rates are both 1000 Hz. The BrainVision Recorder headers specify a 10 s amplifier time constant, a 1000 Hz amplifier high cutoff and a 150 Hz software high cutoff, with notch filtering off. The paper describes offline re-referencing to the average of the mastoids for analysis. The EEG sidecars describe the acquisition reference.

## Event codes

The `trial_type` column of each `*_events.tsv` file holds the recorder marker, for example `Stimulus/S 11`. The key below comes from the comments in the source script `individual_compmemory.m`, and every `*_events.json` file repeats it for each code.

| Quantifier class | Digit load | Quantifier | Noun | Adjective, true | Adjective, false |
|---|---|---|---|---|---|
| Aristotelian | 2 | S 11 | S 12 | S 13 | S 14 |
| Aristotelian | 4 | S 15 | S 16 | S 17 | S 18 |
| Numerical | 2 | S 21 | S 22 | S 23 | S 24 |
| Numerical | 4 | S 25 | S 26 | S 27 | S 28 |
| Proportional positive | 2 | S 31 | S 32 | S 33 | S 34 |
| Proportional positive | 4 | S 35 | S 36 | S 37 | S 38 |
| Proportional negative | 2 | S 41 | S 42 | S 43 | S 44 |
| Proportional negative | 4 | S 45 | S 46 | S 47 | S 48 |

The `value` column is an integer from 1 to 32 assigned to these markers during conversion.

In `*_channels.tsv`, `low_cutoff` is 0.0159 Hz, which is the amplifier's 10 s time constant converted with 1/(2πτ), and `high_cutoff` is the 150 Hz recording software cutoff.

## Ethics & Informed Consent

The paper (https://doi.org/10.1080/23273798.2023.2236253) states: "All participants gave their written informed consent and were compensated with a voucher. The study had been approved prior to commencement by the Norwegian Centre for Research Data (NSD; project nr. 455 334)."

## How to acknowledge

Bremnes, H. S., Szymanik, J., & Baggio, G. (2024). *The interplay of computational complexity and memory load during quantifier verification*. Language, Cognition and Neuroscience. https://doi.org/10.1080/23273798.2023.2236253

## Source

Bremnes, H. S., Szymanik, J., & Baggio, G. DataverseNO, version 1.0. DOI [10.18710/LODKEF](https://doi.org/10.18710/LODKEF). The data are released under CC0-1.0 (see `LICENSE`).

## De-identification

The current 48 BrainVision headers omit the impedance measurement clock time and retain the impedance values. The 48 marker files omit the New Segment timestamps, and the 48 scan tables use `n/a` for `acq_time`.

Earlier commits retain 48 marker files and 48 scan tables with recording dates and times. Earlier versions of the 48 headers also contain impedance measurement times.
