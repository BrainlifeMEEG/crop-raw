<h1 align="center">Crop raw data</h1>

<p align="center">
  Crops continuous MEG/EEG data (MNE raw FIF) to a time window between tmin and tmax seconds with MNE-Python raw.crop.
</p>

<p align="center">
  <a href="https://github.com/brainlife/abcd-spec"><img src="https://img.shields.io/badge/ABCD_Spec-v1.1-green.svg" alt="ABCD Spec v1.1"></a>
  <a href="https://doi.org/10.25663/brainlife.app.940"><img src="https://img.shields.io/badge/Brainlife-brainlife.app.940-blue.svg" alt="Run on brainlife.io"></a>
  <a href="license.txt"><img src="https://img.shields.io/badge/License-AGPL--3.0-lightgrey.svg" alt="License"></a>
</p>

## At a glance

<!-- brainlife-app:begin (generated from the App manifest; edit the manifest, not this block) -->

> **Crops continuous MEG/EEG data (MNE raw FIF) to a time window between tmin and tmax seconds with MNE-Python raw.crop.**

Loads the raw recording with `mne.io.read_raw_fif` and keeps only the interval [tmin, tmax] with `raw.crop` (from the start or to the end when either is empty), saving `raw.fif`. Use it to drop unwanted parts of a recording, such as the period before the task starts, before further processing. It also writes a `product.json` with the original and cropped durations and the recording information before and after cropping.

| | |
|---|---|
| **Inputs** | `neuro/meeg/mne/raw` |
| **Outputs** | `neuro/meeg/mne/raw` |
| **Container** | `brainlifemeeg/mne:1.12.1` |
| **Resources** | 4 CPUs · 20 GB memory · 2 h walltime |
| **Run it** | [doi.org/10.25663/brainlife.app.940](https://doi.org/10.25663/brainlife.app.940) |

#### Inputs

| Input | Datatype | Required | Description |
|---|---|---|---|
| `mne` | `neuro/meeg/mne/raw` | yes | Continuous MEG/EEG recording (MNE raw FIF) to crop. |

#### Outputs

| Output | Datatype | Description |
|---|---|---|
| `out_dir` | `neuro/meeg/mne/raw` | Cropped data (`raw.fif`). |

<details>
<summary><b>Parameters</b> (2)</summary>

| Parameter | Type | Default | Description |
|---|---|---|---|
| `tmin` | number | required | Start time of the raw data to use in seconds (must be >= 0). Blank or `null` = no limit: the data are kept from the start of the recording. |
| `tmax` | number | required | End time of the raw data to use in seconds (cannot exceed data duration). Blank or `null` = no limit: the data are kept until the end of the recording. |

</details>

<!-- brainlife-app:end -->

## Running the App

### On brainlife.io

Open the App at [doi.org/10.25663/brainlife.app.940](https://doi.org/10.25663/brainlife.app.940), select the input data (`mne`, `neuro/meeg/mne/raw`) from your project, set `tmin` and `tmax` (leave blank for no limit) and press **Execute**. The cropped recording (`out_dir/raw.fif`) is saved to your project as `neuro/meeg/mne/raw`.

### Locally

You need [Singularity/Apptainer](https://apptainer.org/) (the App runs in `brainlifemeeg/mne:1.12.1`).

1. Clone this repository with its submodule:

   ```bash
   git clone --recurse-submodules --branch v1.0 https://github.com/BrainlifeMEEG/crop-raw.git
   cd crop-raw
   ```

2. Create `config.json` with the path to the input and the parameters (use `null` for no limit):

   ```json
   {
       "mne": "/path/to/sub-01_task-example_raw.fif",
       "tmin": 10,
       "tmax": 120
   }
   ```

3. Run `./main`.

## Configuration Parameters

| key | type | default | description |
|---|---|---|---|
| `tmin` | number | required | Start time in seconds for cropping (must be >= 0). Blank or `null` = no limit: the data are kept from the beginning of the recording. |
| `tmax` | number | required | End time in seconds for cropping (cannot exceed data duration). Blank or `null` = no limit: the data are kept until the end of the recording. |

## Local Testing

```bash
# Update config.json with your data path and desired tmin/tmax
# Then run:
python main.py
```

## Technical Details

### Cropping Implementation

- Uses MNE-Python's `raw.crop(tmin, tmax)` method
- `tmin=null` defaults to the start of the recording (t=0)
- `tmax=null` defaults to the end of the recording
- Times are specified in seconds relative to the recording start
- The crop is applied in-place after loading (data is preloaded for efficiency)

## Citing

If you use this App, please cite it, the software it builds on and brainlife.io:

- Crop raw data. brainlife.io App. [doi:10.25663/brainlife.app.940](https://doi.org/10.25663/brainlife.app.940)
- Gramfort A, et al. MEG and EEG data analysis with MNE-Python. Front Neurosci 7(267):1-13 (2013). [doi:10.3389/fnins.2013.00267](https://doi.org/10.3389/fnins.2013.00267)
- Hayashi S, Caron BA, Heinsfeld AS, et al. brainlife.io: a decentralized and open-source cloud platform to support neuroscience research. *Nature Methods* 21:809–813 (2024). [doi:10.1038/s41592-024-02237-2](https://doi.org/10.1038/s41592-024-02237-2)
- Avesani P, McPherson B, Hayashi S, et al. The open diffusion data derivatives, brain data upcycling via integrated publishing of derivatives and reproducible open cloud services. *Scientific Data* 6:69 (2019). [doi:10.1038/s41597-019-0073-y](https://doi.org/10.1038/s41597-019-0073-y)

## Authors

- Maximilien Chaumon (https://github.com/dnacombo)

## Funding

[![Wellcome-226486/Z/22/Z](https://img.shields.io/badge/Wellcome-226486%2FZ%2F22%2FZ-purple.svg)](https://wellcome.org/)
[![NIH-NINDS-U24NS140384](https://img.shields.io/badge/NIH_NINDS-U24NS140384-green.svg)](https://reporter.nih.gov/project-details/11261037)
[![NIH-NINDS-UM1NS132207](https://img.shields.io/badge/NIH_NINDS-UM1NS132207-green.svg)](https://reporter.nih.gov/project-details/11411328)
[![NIH-NIBIB-R01EB029272](https://img.shields.io/badge/NIH_NIBIB-R01EB029272-green.svg)](https://reporter.nih.gov/project-details/10262925)
[![NIH-NIBIB-R01EB030896](https://img.shields.io/badge/NIH_NIBIB-R01EB030896-green.svg)](https://reporter.nih.gov/project-details/10428625)
[![NIH-NIMH-R01MH126699](https://img.shields.io/badge/NIH_NIMH-R01MH126699-green.svg)](https://reporter.nih.gov/project-details/10460628)
[![NIH-NIDCD-R01DC020088](https://img.shields.io/badge/NIH_NIDCD-R01DC020088-green.svg)](https://reporter.nih.gov/project-details/11140284)
[![NSF-BCS-1734853](https://img.shields.io/badge/NSF_BCS-1734853-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1734853)
[![NSF-BCS-2203524](https://img.shields.io/badge/NSF_BCS-2203524-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2203524)
[![NSF-IIS-1636893](https://img.shields.io/badge/NSF_IIS-1636893-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1636893)
[![NSF-OAC-2148729](https://img.shields.io/badge/NSF_OAC-2148729-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148729)
[![NSF-IIS-1912270](https://img.shields.io/badge/NSF_IIS-1912270-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1912270)
[![NSF-IIS-2148700](https://img.shields.io/badge/NSF_IIS-2148700-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=2148700)
[![NSF-OAC-1916518](https://img.shields.io/badge/NSF_OAC-1916518-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1916518)
[![ANR-20-NEUC-0004](https://img.shields.io/badge/ANR-20--NEUC--0004-orange.svg)](https://anr.fr/Project-ANR-20-NEUC-0004/)

<sub>brainlife.io, which runs this App, is publicly funded by Wellcome, the U.S. National Institutes of Health and the U.S. National Science Foundation; acknowledging that support helps keep it running. These Apps were also supported by the French Agence Nationale de la Recherche (ANR-20-NEUC-0004).</sub>

## License

Copyright (c) 2026 MEEG Brainlife team. Licensed under AGPL-3.0, see [license.txt](license.txt).
