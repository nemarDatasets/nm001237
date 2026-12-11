[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001237-blue)](https://doi.org/10.82901/nemar.nm001237)

# Eyeblink Artifact Dry EEG Datasets

## What this dataset is

BIDS (raw) EEG dataset: Eyeblink Artifact Dry EEG Datasets. This deposit contains 12 participant(s); 12 EEG recording(s); task(s): eyeblinkdatasetdry. Source record: https://figshare.com/articles/dataset/Eyeblink_Artifact_Dry_EEG_Datasets/5537293/1.
Description of the upstream record (as written by its authors; it describes the whole upstream record, not only the files in this release): Datasets containing EEG.mat structures with raw (unprocesed) data, channel locations, and data characteristics. Data contains eyeblink artifacts used to train and test SVM classifier.

This BIDS-EEG dataset contains 12 recordings from 12 subject labels, 0.89 h of data in total (measured from the converted files).


## Citation and contact

Gabriella Tamburro, David B. Stone, Silvia Comani, Jens Haueisen, Patrique Fiedler. "Eyeblink Artifact Dry EEG Datasets". https://figshare.com/articles/dataset/Eyeblink_Artifact_Dry_EEG_Datasets/5537293/1. This deposit is a BIDS conversion of that release (EEGLAB arrays rewritten as BrainVision IEEE float32; see What was converted).

## Source
Upstream record: Eyeblink Artifact Dry EEG Datasets, https://doi.org/10.6084/m9.figshare.5537293.v1 (version 1, CC-BY-4.0)
Associated publication: https://doi.org/10.7717/peerj.4380, retrieved 2026-12-06.
Participant count: the 12 subject labels come from the upstream file and folder names; no mapping of labels to participants was added or inferred.

## What was converted
- 12 upstream file(s) (12 .mat), each holding an EEGLAB EEG struct (fields data, srate, chanlocs, event), were read with scipy / h5py / numpy and written as BrainVision files (`.vhdr/.vmrk/.eeg`, IEEE float32); the first and the last 30 000 samples of every recording agree with the source to float32 precision (largest relative difference 5.5e-08). Sampling rate(s) in this release: 1024 Hz. Subject, session, task and run labels come from the upstream file and folder names.
- Basis of the sampling rate (12 recording(s)): EEG.srate of the file.
- Basis of the channel names (12 recording(s)): EEG.chanlocs.labels of the file.
- Basis of the unit (12 recording(s)): microvolts, the unit of the EEGLAB data structure (complete EEG struct).
- No filtering, resampling, re-referencing or rescaling was applied here beyond the value-preserving change of the unit to the one the writer stores. 
- No event markers were read from the source files.

## Ethics

From Tamburro et al. (2018, PeerJ, doi:10.7717/peerj.4380): The Comitato Etico per la Ricerca Biomedica of the University "G. d'Annunzio" of Chieti-Pescara (Italy) approved to carry out the study within its facilities (Ethical Application Ref. n. 10-21/05/2015). All participants gave written informed consent prior to participation.

## What was left out
The upstream record lists no other files. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars; signal values were carried over as described in What was converted. Sidecar sampling frequency: 1024.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json (from Tamburro et al., PeerJ 2018, doi:10.7717/peerj.4380): Approved by the Comitato Etico per la Ricerca Biomedica of the University "G. d'Annunzio" of Chieti-Pescara (Ethical Application Ref. n. 10-21/05/2015).

## At a glance

- 12 participant(s); 12 EEG recording(s); task(s): eyeblinkdatasetdry; device (sidecar): n/a; sampling 1024.0 Hz (values carried over as described in What was converted).
