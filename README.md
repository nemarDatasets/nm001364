[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001364-blue)](https://doi.org/10.82901/nemar.nm001364)

# LOVW-8.5K: derivative ICA-cleaned EEG during handwriting of letters L, O, V and W in 19 sessions

This BIDS dataset is a derivative of the LOVW-8.5K deposit: it holds only the paper ICA-cleaned EEG (0.3-40 Hz band-pass, deposited at 100 Hz; acquisition at 1000 Hz) during handwriting of the letters L, O, V and W, converted to BrainVision without added filtering, re-referencing or resampling.

## Source

- Source title: LOVW-8.5K
- Upstream title: LOVW-8.5K: EEG during handwriting of the letters L, O, V and W
- Source record: Ravishankar, Srinivas; Ghosh, Ishayu; Zajzon, Nora; Fei, Teng; de Sa, Virginia. "LOVW-8.5K: EEG during handwriting of the letters L, O, V and W". https://huggingface.co/datasets/Ouroboros/LOVW-8.5K/tree/0e813533c238ec868e9736569275d1ba538c1d8a (Hugging Face commit 0e813533c238ec868e9736569275d1ba538c1d8a, Croissant version 1.1.0).
- Licence of the source record: Creative Commons Attribution 4.0 International. This dataset is distributed under the same licence (`CC-BY-4.0`).
- Code: https://github.com/Srinivas-R/LOVW-8.5K
- Companion paper: Ravishankar et al., Handwriting decoding as a challenging motor task for EEG Foundation Models, Advances in Neural Information Processing Systems (NeurIPS), Evaluations and Datasets Track, 2026. The deposit states that it accompanies this paper; no paper DOI is stated in the deposit, so none is cited here.
- Canonical-upstream proof: the Hugging Face repository is the original deposit for this study, not a copy of another archive. Its card gives `pretty_name` LOVW-8.5K and licence `cc-by-4.0` at the pinned commit; its `croissant.json` (version 1.1.0) names the same five creators as the paper citation, gives this repository as its URL and the code repository above as `sameAs`; the README links that code repository and states the CC BY 4.0 licence. A live duplicate check with the deposit title and the paper title found no matching NEMAR or OpenNeuro dataset. The conversion therefore cites the pinned Hugging Face commit as its source.

## What was converted and what was left out

- Converted: 19 EEGLAB recordings, one per upstream session folder (header and data file each), selected as the file in `preprocessed/0.3_40/` whose name contains the ICA-cleaned marker at 100 Hz. Each was rewritten as BrainVision (header, marker and data files, IEEE float32) with MNE-BIDS; sample values agree with the deposited files to float32 precision and every event marker inside the recorded samples was preserved. Tablet traces stored as EEG upstream keep their stored numbers and are typed `MISC` here. Recording start information was cleared (`acq_time` is `n/a`); no signal filtering, re-referencing, resampling or epoching was added.
- Left out: 62 deposited header files holding the same trials at other stages: 20 files at 0.3-3 Hz and 10 Hz, 27 merged intermediate files (200-1000 Hz), 12 filtered files at 0.3-40 Hz before ICA cleaning (including one interpolated-channel variant), and 3 files in the discarded run folder whose first run had doubled cue timings. The deposit text files and this conversion (not the deposited signals) remain described here; the omitted variants remain available in the source record.
- Sessions: the deposit holds 19 session folders. Two folders that the paper does not use are converted like the rest and are counted in every total in this README; the remaining 17 folders are the sessions used in the paper.

## Participants and recordings

- Participants: 4. `participants.tsv` lists the labels only; the deposit identifies participants only by code and states no per-person demographics, so none are listed.
- Recordings: 19 continuous recordings in 17 BIDS sessions, 9.33 hours in total (9.325506 h measured from the file headers). Motor-execution recordings: 11; motor-imagery recordings: 8.
- Participant labels match the deposit codes for the same person. Session labels give the deposit session number (`ses-01`, `ses-02`, and so on); sessions are numbered rather than dated in the deposit (0 to 787 days after each first session). Task labels come from the deposit paradigm token in each folder name: `motorexecution` means the letter was written with a stylus on a tablet, `motorimagery` means the letter was imagined without pen movement. In the two BIDS sessions that hold two recordings, `run-01` and `run-02` distinguish the two deposited folders for that session (a split pair and the index-variant pair, pooled upstream as one session count). One motor-imagery session label follows its folder name; the deposit notes that its paradigm is inferred from its flat tablet traces and that the session is not used in the paper.
- Trial counts in the deposit table are trials kept after artifact rejection. Event counts in the converted files were preserved as recorded, including index-variant markers that the paper analysis ignores.

## Channels

- 2 recording(s) with 32 channels (29 EEG + 3 MISC); 17 recording(s) with 34 channels (31 EEG + 3 MISC). EEG electrodes follow the deposit order (10-10 system). The online reference was Cz, which is absent as a data channel in the 34-channel montage and stored as a data channel in the 32-channel montage; each sidecar states which case holds. Pen-tip velocity and pen-contact traces (`Vx`, `Vy`, `penDown`) are kept as `MISC` channels with unit `n/a`; EEG channels are in microvolts at 100 Hz. No reference channel was added and no average re-reference was applied in this conversion.

## Events

- `events.tsv` preserves the EEGLAB markers as recorded. Go cues (`L_fixation`, `O_fixation`, `V_fixation`, `W_fixation`) mark the 1000 ms fixation window for cue-locked epochs; pen-touch and pen-leave markers occur in motor-execution recordings only; letter-shown markers, blank-screen markers, merged-run boundaries and blink markers are kept with the meanings stated in `events.json`. Markers for index-variant trials carry the same names with an index suffix and are documented in `events.json`; any marker without a stated meaning is described there as not documented upstream.

## Ethics

`EthicsApprovals` quotes the deposit Ethics section for this cohort: "data collection was approved by the UC San Diego Institutional Review Board (protocol #806694)."

## Other content

- `derivatives/neuralreport/`: an automated signal-quality summary (HTML report and JSON summary) computed from the converted recordings. It is not part of the source record.
- `sourcedata/README`: the pinned source citation. `code/lovw_conversion.json`: aggregate conversion counts and the event vocabulary.

## Citation

Please cite the source record (Ravishankar, Ghosh, Zajzon, Fei & de Sa, "LOVW-8.5K: EEG during handwriting of the letters L, O, V and W", https://huggingface.co/datasets/Ouroboros/LOVW-8.5K/tree/0e813533c238ec868e9736569275d1ba538c1d8a) and the companion paper (Ravishankar et al., Handwriting decoding as a challenging motor task for EEG Foundation Models, NeurIPS Evaluations and Datasets Track, 2026).
