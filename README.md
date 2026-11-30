[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001010-blue)](https://doi.org/10.82901/nemar.nm001010)

# Neural selectivity for social interactions in the infant brain

## What this dataset is
This is a DERIVATIVE dataset. It does not contain raw continuous fNIRS recordings. Each `*_nirs.snirf` file holds
the trial-averaged response of one participant for one condition (MNE-Python Evoked objects from the authors' `all_evokeds_*.pkl` files).

The OSF project description does not describe the signal processing; the shared data files are pickled MNE-Python Evoked (trial-average) objects per cohort. The processing is described in the associated manuscript (doi:10.1016/j.isci.2026.116287; preprint doi:10.31234/osf.io/qydmj_v1).

The source record offers only these processed responses; the raw continuous recordings are not part of it.

## Contents
- 61 participants, 163 files. Task labels (files): interacting (61), noninteracting (61), single (41).
- Each file is one averaged response of 16.1219-18.2477 s sampled at 5.08626, 5.42535 Hz: HbO and HbR concentration changes per channel (channels.tsv labels the unit M, mol/L; the source files do not state a unit and values are of order 1e-6 or smaller).
- Sidecars declare `RecordingType: epoched` with `EpochLength` equal to the length of the averaged response; the
  events file marks the stimulus onset inside the averaged window as stored in the source.

## Conversion done for NEMAR
Format conversion only: the authors' processed export was written to SNIRF (processed data type 99999) with BIDS sidecars. No filtering, averaging, baseline correction or rescaling.

## Source and licence
- Source record: https://osf.io/874rw/ (doi:10.17605/osf.io/874rw), licence CC-BY-4.0.
- Record creators: Manuel Mello; Emilie Serraille; Jean-Rémy Hochmann; Liuba Papeo.
- Associated paper(s): https://doi.org/10.1016/j.isci.2026.116287, https://doi.org/10.31234/osf.io/qydmj_v1

## Ethics
Experiments were carried out in accordance with the Declaration of Helsinki (World Medical Association, 2013), and approved by the local ethics committee (CPP Sud-Est II, protocol number: 2023-A00545-40). (europepmc:PMC13264107 (title-matched doi:10.1016/j.isci.2026.116287))
## SNIRF container notes
- `/nirs/probe/wavelengths` holds `[0, 0]`. The source does not state the wavelengths. The two zeros are a placeholder, not acquisition values; they are present only because some readers (for example `mne.io.read_raw_snirf`) require the field before they open a file of concentrations.
- All 163 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
