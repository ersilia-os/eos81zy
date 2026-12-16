# Antimicrobial activity prediction against Enterococcus faecium from public ChEMBL data

Bioactivity prediction of growth inhibition in Enterococcus faecium, trained as binary (active/inactive) classifiers from publicly available data in ChEMBL. Independent models are trained on multiple bioactivity datasets, corresponding to single-point (Inhibition) and dose-response (MIC) assays, among others. A ranking score is provided for each model alongside a combined consensus score.

This model was incorporated on 2026-05-19.
Last packaged on 2026-12-06.

## Information
### Identifiers
- **Ersilia Identifier:** `eos81zy`
- **Slug:** `antimicrobial-activity-efaecium`

### Domain
- **Task:** `Annotation`
- **Subtask:** `Activity prediction`
- **Biomedical Area:** `Antimicrobial resistance`
- **Target Organism:** `Enterococcus faecium`
- **Tags:** `Gram-positive bacteria`, `ESKAPE`, `Antimicrobial activity`, `ChEMBL`

### Input
- **Input:** `Compound`
- **Input Dimension:** `1`

### Output
- **Output Dimension:** `9`
- **Output Consistency:** `Fixed`
- **Interpretation:** Rank score (calibrated against 50K drug-like molecules; 0.65 beats 99% of them) for antimicrobial activity against Enterococcus faecium from 8 ChEMBL-trained sub-models, plus a consensus score weighted by sub-model performance and training-set size.

Below are the **Output Columns** of the model:
| Name | Type | Direction | Description |
|------|------|-----------|-------------|
| consensus_score | float | high | Consensus across the 8 sub-models weighted by AUPRC lift and training-set size on the same rank scale as the sub-models. Calibrated against a reference library of 50K drug-like molecules so that a score of 0.65 is better than 99% of them. Recommended threshold: 0.65. |
| chembl_single_point_0 | float | high | Rank score from sub-model trained on ChEMBL single-point low-data catch-all pool of 21 assays (135 compounds). Calibrated against a reference library of 50K drug-like molecules so that a score of 0.65 is better than 99% of them. Recommended threshold: 0.65. |
| chembl_dose_response_0 | float | high | Rank score from sub-model trained on ChEMBL dose-response signal-based pool of 165 assays (1596 compounds). Calibrated against a reference library of 50K drug-like molecules so that a score of 0.65 is better than 99% of them. Recommended threshold: 0.65. |
| chembl_dose_response_1 | float | high | Rank score from sub-model trained on ChEMBL dose-response signal-based pool of 57 assays (911 compounds). Calibrated against a reference library of 50K drug-like molecules so that a score of 0.65 is better than 99% of them. Recommended threshold: 0.65. |
| chembl_dose_response_2 | float | high | Rank score from sub-model trained on ChEMBL dose-response signal-based pool of 69 assays (883 compounds). Calibrated against a reference library of 50K drug-like molecules so that a score of 0.65 is better than 99% of them. Recommended threshold: 0.65. |
| chembl_dose_response_3 | float | high | Rank score from sub-model trained on ChEMBL dose-response signal-based pool of 56 assays (677 compounds). Calibrated against a reference library of 50K drug-like molecules so that a score of 0.65 is better than 99% of them. Recommended threshold: 0.65. |
| chembl_dose_response_4 | float | high | Rank score from sub-model trained on ChEMBL dose-response signal-based pool of 61 assays (672 compounds). Calibrated against a reference library of 50K drug-like molecules so that a score of 0.65 is better than 99% of them. Recommended threshold: 0.65. |
| chembl_dose_response_5 | float | high | Rank score from sub-model trained on ChEMBL dose-response signal-based pool of 43 assays (644 compounds; incl. 117 added negatives). Calibrated against a reference library of 50K drug-like molecules so that a score of 0.65 is better than 99% of them. Recommended threshold: 0.65. |
| chembl_dose_response_6 | float | high | Rank score from sub-model trained on ChEMBL dose-response signal-based pool of 29 assays (510 compounds; incl. 19 added negatives). Calibrated against a reference library of 50K drug-like molecules so that a score of 0.65 is better than 99% of them. Recommended threshold: 0.65. |


### Source and Deployment
- **Source:** `Local`
- **Source Type:** `Internal`
- **DockerHub**: [https://hub.docker.com/r/ersiliaos/eos81zy](https://hub.docker.com/r/ersiliaos/eos81zy)
- **Docker Architecture:** `AMD64`, `ARM64`
- **S3 Storage**: [https://ersilia-models-zipped.s3.eu-central-1.amazonaws.com/eos81zy.zip](https://ersilia-models-zipped.s3.eu-central-1.amazonaws.com/eos81zy.zip)
- **Apptainer**: [https://models-sif.s3.eu-north-1.amazonaws.com/eos81zy_v1.sif](https://models-sif.s3.eu-north-1.amazonaws.com/eos81zy_v1.sif)

### Resource Consumption
- **Model Size (Mb):** `137`
- **Environment Size (Mb):** `7967`
- **Image Size (Mb):** `3942.61`

**Computational Performance (seconds):**
- 10 inputs: `48.94`
- 100 inputs: `42.22`
- 10000 inputs: `1169.37`

### References
- **Source Code**: [https://github.com/ersilia-os/chembl-antimicrobial-models](https://github.com/ersilia-os/chembl-antimicrobial-models)
- **Publication**: [https://github.com/ersilia-os/chembl-antimicrobial-models](https://github.com/ersilia-os/chembl-antimicrobial-models)
- **Publication Type:** `Other`
- **Publication Year:** `2026`
- **Ersilia Contributor:** [arnaucoma24](https://github.com/arnaucoma24)

### License
This package is licensed under a [GPL-3.0](https://github.com/ersilia-os/ersilia/blob/master/LICENSE) license. The model contained within this package is licensed under a [GPL-3.0-or-later](LICENSE) license.

**Notice**: Ersilia grants access to models _as is_, directly from the original authors, please refer to the original code repository and/or publication if you use the model in your research.


## Use
To use this model locally, you need to have the [Ersilia CLI](https://github.com/ersilia-os/ersilia) installed.
The model can be **fetched** using the following command:
```bash
# fetch model from the Ersilia Model Hub
ersilia fetch eos81zy
```
Then, you can **serve**, **run** and **close** the model as follows:
```bash
# serve the model
ersilia serve eos81zy
# generate an example file
ersilia example -n 3 -f my_input.csv
# run the model
ersilia run -i my_input.csv -o my_output.csv
# close the model
ersilia close
```

## About Ersilia
The [Ersilia Open Source Initiative](https://ersilia.io) is a tech non-profit organization fueling sustainable research in the Global South.
Please [cite](https://github.com/ersilia-os/ersilia/blob/master/CITATION.cff) the Ersilia Model Hub if you've found this model to be useful. Always [let us know](https://github.com/ersilia-os/ersilia/issues) if you experience any issues while trying to run it.
If you want to contribute to our mission, consider [donating](https://www.ersilia.io/donate) to Ersilia!
