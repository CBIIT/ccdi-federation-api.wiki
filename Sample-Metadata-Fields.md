### **`age_at_diagnosis`**

The approximate age of diagnosis in days.

* When the age at diagnosis is collected by the source server in days, the
number of days is reported directly.
* When the age at diagnosis is collected by the source server in years, the
number of years is multiplied by 365.25 to arrive at an approximate number
of days.



### **`disease_phase`**

**Formal Name: `caDSR CDE 12217251 v1.00`** ([Link](https://cadsr.cancer.gov/onedata/dmdirect/NIH/NCI/CO/CDEDD?filter=CDEDD.ITEM_ID=12217251%20and%20ver_nr=1))

This metadata element is defined by the caDSR as "The stage or period of an individual's treatment process during which relevant observations were recorded.".

| Permissible Value | Description | VM Long Name | VM Public ID | Concept Code | Begin Date |
|:-- | -- | -- | -- | -- | -- |
| `Post-Mortem` | After death. Often used to describe an autopsy. | Postmortem | 5236215 | C94193 | 03/10/2023 |
| `Not Reported` | Not provided or available. | Not Reported | 5612322 | C43234 | 03/09/2023 |
| `Unknown` | Not known, not observed, not recorded, or refused. | Unknown | 4266671 | C17998 | 03/09/2023 |
| `Initial Diagnosis` | The first diagnosis of the individual's condition. | Initial Diagnosis | 8002761 | C156813 | 12/27/2022 |
| `Progression` | The worsening of a disease over time | Disease Progression | 2816916 | C17747 | 2/27/2022 |
| `Refractory` | Not responding to treatment. | Refractory | 2566882 | C38014 | 12/27/2022 |
| `Relapse` | The return of a disease after a period of remission. | Recurrent Disease | 3828963 | C38155 | 12/27/2022 |
| `Relapse/Progression` | Either the return of the disease or the progression of the disease. | Disease Relapse/Progression | 12217248 | C174991 | 12/27/2022 |


### **`tissue_type`**

**Formal Name: `caDSR CDE 5432687 v2.00`** ([Link](https://cadsr.cancer.gov/onedata/dmdirect/NIH/NCI/CO/CDEDD?filter=CDEDD.ITEM_ID=5432687%20and%20ver_nr=2))

This metadata element is defined by the caDSR as "Text term that represents a description of the kind of tissue collected with respect to disease status or proximity to tumor tissue."

| Permissible Value | Description | VM Long Name | VM Public ID | Concept Code | Begin Date |
|:-- | -- | -- | -- | -- | -- |
| `Not Reported` | Not provided or available. | Not Reported | 5612322 | C43234 | 10/03/2023 |
| `Abnormal` | Deviating in any way from the state, position, structure, condition, behavior, or rule which is considered a norm. | Abnormal | 4265117 | C25401 | 08/25/2016 |
| `Normal` | Being approximately average or within certain limits; conforming with or constituting a norm or standard or level or type or social norm. | Normal | 4494160 | C14165 | 08/25/2016 |
| `Peritumoral` | Located in tissues surrounding a tumor. | Peritumoral | 4633527 | C119010 | 08/25/2016 |
| `Tumor` | A tumor composed of atypical neoplastic, often pleomorphic cells that invade other tissues.  Malignant neoplasms usually metastasize to distant anatomic sites and may recur after excision.  The most common malignant neoplasms are carcinomas (adenocarcinomas or squamous cell carcinomas), Hodgkin's and non-Hodgkin's lymphomas, leukemias, melanomas, and sarcomas. -- 2004 | Malignant Neoplasm | 2749852 | C9305 | /25/2016 |
| `Non-neoplastic` | An operation in which a term denies or inverts the meaning of another term or construction.: Exhibiting characteristics of independently proliferating cells, notably altered morphology, growth characteristics, and/or biochemical and molecular properties. | Non-Neoplastic | 5828001 | C25594:C45315 | 05/16/2017 |
| `Unavailable` | The desired information is not available. | Unavailable | 5828000 | C126101 | 05/16/2017 |
| `Unknown` | Not known, not observed, not recorded, or refused. | Unknown | 2572577 | C17998 | 05/16/2017 |
| `Unspecified` | Not stated explicitly or in detail. | Unspecified | 2573360 | C38046 | 05/16/2017 |


### **`tumor_classification`**

**Formal Name: `caDSR CDE 12922545 v1.00`** ([Link](https://cadsr.cancer.gov/onedata/dmdirect/NIH/NCI/CO/CDEDD?filter=CDEDD.ITEM_ID=12922545%20and%20ver_nr=1))

This metadata element is defined by the caDSR as "The classification of a tumor based primarily on histopathological characteristics.".

| Permissible Value | Description | VM Long Name | VM Public ID | Concept Code | Begin Date |
|:-- | -- | -- | -- | -- | -- |
| `Metastatic` | A term referring to the clinical or pathologic observation of a tumor extension from its original site of growth to another anatomic site. | Metastatic | 5189148 | C14174 | 02/23/2023 |
| `Not Reported` | Not provided or available. | Not Reported | 5612322 | C43234 | 02/23/2023 |
| `Primary` | A tumor at the original site of origin. | Primary tumor | 5189150 | C8509 | 02/23/2023 |
| `Regional` | A disease or condition that extends beyond the site and spreads into adjacent tissues and regional lymph nodes. | Regional Disease | 2971661 | C41844 | 02/23/2023 |
| `Unknown` | Not known, not observed, not recorded, or refused. | Unknown | 4266671 | C17998 | 02/23/2023 |


### **`tumor_tissue_morphology`**

**Formal Name: `caDSR CDE 11326261 v1.00`** ([Link](https://cadsr.cancer.gov/onedata/dmdirect/NIH/NCI/CO/CDEDD?filter=CDEDD.ITEM_ID=11326261%20and%20ver_nr=1))

This metadata element is defined by the caDSR as "The microscopic anatomy of normal and abnormal cells and tissues of the specimen as captured in the morphology codes of the International Classification of Diseases for Oncology, 3rd Edition (ICD-O-3)."

* **icd_o_3.** The ICD-O-3 code.


### **`age_at_collection`**

The approximate age of collection in days.

* When the age at collection is collected by the source server in days, the
number of days is reported directly.
* When the age at collection is collected by the source server in years, the
number of years is multiplied by 365.25 to arrive at an approximate number
of days.