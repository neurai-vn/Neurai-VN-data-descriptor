# A multimodal digital phenotyping dataset for depression and anxiety assessment under free-living conditions

[![Version](https://img.shields.io/badge/version-1.0.4-2ea44f?style=for-the-badge)](https://github.com/neurai-vn/Neurai-VN-SciData)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC--BY%204.0-purple?style=for-the-badge)](https://creativecommons.org/licenses/by/4.0/)
[![Zenodo](https://img.shields.io/badge/Zenodo-10.5281%2Fzenodo.24961549-1682D4?style=for-the-badge&logo=zenodo&logoColor=white)](https://doi.org/10.5281/zenodo.24961549)


<!-- --- -->



## Table of Contents
- [Abstract](#abstract)
- [Folder Structure](#folder-structure)
- [Data Installation](#data-installation)
- [Data Sample](#data-sample)
- [Data Availability](#data-availability)
- [Usage Notes](#data-availability)
- [Release History](#release-history)
- [Contact](#contact)
- [Citation](#citation)

---

## 1. Overview
**Abstract:**
Despite affecting hundreds of millions of people globally, depression and anxiety remain understudied through digital phenotyping in resource-constrained settings, where limited clinical capacity highlights the need for scalable monitoring. In this work, we present Neurai-VN, a multimodal dataset from a Vietnamese population integrating passive sensing and active assessments across multiple temporal scales. Data were collected from 100 Vietnamese adults recruited from the general population over two weeks. Participants were grouped into four mutually exclusive diagnostic groups based on clinical assessments: depressive disorders, anxiety disorders, healthy controls, and other psychiatric conditions. The dataset contains (1) wearable signals and smartphone-derived data captured under free-living conditions; (2) clinical assessment data, including DSM-5-based psychiatric diagnoses and symptom severity ratings; and (3) longitudinal self-reports, including PHQ-9, GAD-7, daily symptom reports, and mood logs. Overall, the released dataset contains 1,730 participant-day records from 13 passive sensing modalities and 3,642 self-report records. The Neurai-VN dataset provides a resource for reproducible computational analyses and machine learning research on multimodal digital phenotyping for mental health-related outcomes.

<!-- <p align="center">
  <img src="asset/datacollection_7x3.41.png" alt="Data collection pipeline description" width="900">
</p>

<p align="center"><em>
Figure 1. Workflow for constructing the \textsc{Neurai-VN} dataset. 
</em></p> -->

**Ethical Approval:**
Institutional Review Board (IRB) of Neurology Department, Nguyen Tri Phuong Hospital, Ho Chi Minh City, Vietnam
Approval numbers: 1387/NTP-HĐĐĐ (for data collection approval at Nguyen Tri Phuong Hospital) and 1996/NTP-HĐĐĐ (for data collection approval at Menthy Clinic).




---

## 2. Folder Structure
- The dataset is distributed as CSV exports, and organized into two main directories: ```metadata/``` and ```participant/```
- The folder "participant/" contains separate de-identified folder for each participant (e.g.,P0001). 
- Each participant folder contains 16 CSV data files. Each CSV includes the common columns ```timestamp``` and ```public_id```, followed by modality-specific channels. All timestamps are reported in local time.
- **Missing Files**: Due to technical issues from either subject's smartphone or data retrieval process, the following modalities are unavailable for the specified participants:
  - accelerometer: P0002, P0005, P0006, 
  - gyroscope: P0002, P0005, P0006, P0070, P0078, P0081
  - battery: P0002, P0005, P0006
  - network: P0002, P0005, P0006
  - gad7: P0031 

```
├── metadata/
│   ├── annotation.csv
│   └── study_info.csv
│
├── participant/
│   ├── P0001/
│   │   ├── wearable/
│   │   │   ├── P0001_azmts.csv
│   │   │   ├── P0001_ats.csv
│   │   │   ├── P0001_breathingRate.csv
│   │   │   ├── P0001_hrts.csv
│   │   │   ├── P0001_skinTemp.csv
│   │   │   ├── P0001_sleep.csv
│   │   │   └── P0001_spo2.csv
│   │   │
│   │   ├── smartphone/
│   │   │   ├── P0001_accelerometer.csv
│   │   │   ├── P0001_appstate.csv
│   │   │   ├── P0001_gyroscope.csv
│   │   │   ├── P0001_battery.csv
│   │   │   └── P0001_network.csv
│   │   │
│   │   └── self_report/
│   │       ├── P0001_dailySurvey.csv
│   │       ├── P0001_phq9.csv
│   │       ├── P0001_gad7.csv
│   │       └── P0001_moodLog.csv
│   │
│   ├── P0002/
│   └── P0003/
│   └── ...
```

---

## 3. Data Installation
- For automatic data installation, please follow the instructions below to download and extract the dataset from Zenodo. In addition, please ensure you have the necessary permissions and tools to access the dataset.

```bash
chmod +x script/data_installer.sh
./script/data_installer.sh
```

---

## 4. Data Sample
The figure below shows an example of passive sensing data collected from a real participant. The upper panels present wearable-derived signals, while the lower panels show representative smartphone sensing data.

<p align="center">
  <img src="asset/sample(2).png" alt="Representative passive sensing data from participant P0065" width="900">
</p>

<p align="center"><em>
Figure. Representative passive sensing data from participant P0065 collected between November 1 and November 16. The top row shows wearable-derived measurements, including heart rate, sleep, and step count. The bottom row shows representative smartphone sensing data, including gyroscope, accelerometer, and Wi-Fi connectivity.
</em></p>

---

## 5. Data Availability 
- The NEURAI-VN dataset can be accessed at [https://zenodo.org/records/18976768](https://zenodo.org/records/18976768) upon request.
- Due to the sensitive nature of the human physiological and behavioral data, users must submit an access request (via Zenodo) and sign a Data Use Agreement (DUA) before downloading the dataset. Users are requested to cite the Zenodo record (DOI) in any resulting work(s).

---

## 6. Usage Notes
- The Neurai-VN dataset is currently under submission process to *Sci. Data*. A peer-reviewed publication associated with this dataset will be linked upon publication.
- Users are encouraged to use the dataset for research and educational purposes in multimodal machine learning and mental health digital phenotyping.

---


## 7. Release History

| Version | Release Date | Changes |
|---|---|---|
| **1.0.4** | December 7, 2026 | Updated previously unknown entries in the ```history_psy``` and ```drug_use``` fields of the ```study_info.csv``` file, and added ```sensing_dictionary.xlsx``` 
| **1.0.3** | September 3, 2026 | Correction of some invalid smartphone data in **P0002, P0005, P0006** |
| **1.0.2** | August 16, 2026 | Removed invalid smartphone data in **P0002, P0006, P0070, P0078, and P0081**. |
| **1.0.1** | August 14, 2026 | Updated metadata. Corrected files and file names to ensure consistency with the manuscript. |
| **1.0.0** | May 15, 2026 | Added `P0XXX` ZIP files containing individual participant data files. Updated metadata. |


---

## 8. Contact
- For general inquiries, please contact: [hieu.ph@vinuni.edu.vn](mailto:hieu.ph@vinuni.edu.vn)
- For techincal issues, please contact: [24cuong.pq@vinuni.edu.vn](mailto:24cuong.pq@vinuni.edu.vn)


---

## 9. Citation

If you use this dataset in your research, please cite the dataset on Zenodo.

```bibtex
@dataset{cuong_q_pham_2026_24961549,
  author       = {Cuong Q. Pham and
                  Duong T. H. Vu and
                  Long K. H. Nguyen and
                  Hung K. Nguyen and
                  Thu M. N. Phan and
                  Dung T. T. Duong and
                  Duy T. H. Le and
                  Nicolas Vuillerme and
                  Huong T. T. Ha and
                  Hieu H. Pham},
  title        = {A multimodal digital phenotyping dataset for
                   depression and anxiety assessment under free-
                   living conditions
                  },
  month        = nov,
  year         = 2026,
  publisher    = {Zenodo},
  version      = {1.0.4},
  doi          = {10.5281/zenodo.24961549},
  url          = {https://doi.org/10.5281/zenodo.24961549},
}
```
