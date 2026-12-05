[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001131-blue)](https://doi.org/10.82901/nemar.nm001131)

# Mobile Sleep Lab: Comparison of polysomnographic parameters with a conventional sleep laboratory

## What this dataset is

BIDS (raw) EEG dataset: Mobile Sleep Lab: Comparison of polysomnographic parameters with a conventional sleep laboratory. This deposit contains 15 participant(s); 60 EEG recording(s); task(s): hsl1, hsl2, msl1, msl2. Source record: https://zenodo.org/records/14020530.
In remote areas, visiting a laboratory for sleep testing is inconvenient. We, therefore, developed a Mobile Sleep Lab in a bus powered by fuel cells with two sleep measurement chambers. As the environment in the bus could affect sleep, we examined whether sleep testing in the Mobile Sleep Lab was as feasible as in a conventional sleep laboratory (Human Sleep Lab). We tested 15 healthy adults for four nights using polysomnography (the first two nights at the Human Sleep Lab or Mobile Sleep Lab with a switch to the other facility for the next two nights). Sleep variables of the four measurements were used to assess the discrepancy of different places or different nights. No significant differences were found between the laboratories other than the percentage of total sleep time in stage N3. Next, we analyzed the intraclass correlation coefficient to evaluate the test-retest reliability. The intraclass correlation coefficient between these two measurements: the Human Sleep Lab and Mobile Sleep Lab showed similar reliability for the same sleep variables. The intraclass correlation coefficient revealed that several sleep indexes, such as total sleep time, sleep efficiency, wake after sl

This BIDS dataset contains 60 recordings (60 EDF) from 15 subject labels, 557.1 h of data in total (measured from the file headers).


## Citation and contact

Suzuki, Chihiro, Suzuki, Yoko, Abe, Takashi, Kanbayashi, Takashi, Fukusumi, Shoji, Kokubo, Toshio, Takahara, Isamu, Yanagisawa, Masashi. "Mobile Sleep Lab: Comparison of polysomnographic parameters with a conventional sleep laboratory". https://zenodo.org/records/14020530. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream record: Mobile Sleep Lab: Comparison of polysomnographic parameters with a conventional sleep laboratory, https://doi.org/10.5281/zenodo.14020530 (CC-BY-4.0), retrieved 2026-12-05.
Associated publication: https://doi.org/10.1371/journal.pone.0316579

## What was converted
- Every EEG/physiological recording in EDF, BDF, BrainVision or WFDB format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.
- EDF/BDF files are copied unmodified (no filtering, resampling or channel removal); only the header date, patient and recording fields were anonymised.

## What was left out
Everything that is not a raw recording: stimulus files, analysis code, derived or preprocessed data, documents, spreadsheets and archives. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 500.0 Hz.

## Licence and ethics status (2026-12-05)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: This study was approved by the Tsukuba Clinical Research and Development Organization (Ethics Review No. R01-392) and was pre-registered in the University hospital Medical Information Network Clinical Trials Registry (UMIN-CTR; UMIN000040114). This study has been conducted based on the tenets of the Declaration of Helsinki.

## At a glance

- 15 participant(s); 60 EEG recording(s); task(s): hsl1, hsl2, msl1, msl2; device (sidecar): n/a; sampling 500.0 Hz (conversion is signal-identical; details in Conversion above).
