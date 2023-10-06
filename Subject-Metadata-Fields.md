

### **`sex`** 

**Formal Name: `caDSR CDE 6343385 v1.00` ([Link](https://cadsr.cancer.gov/onedata/dmdirect/NIH/NCI/CO/CDEDD?filter=CDEDD.ITEM_ID=6343385%20and%20ver_nr=1))**
 
This metadata element is defined by the caDSR as "Sex of the subject as determined by the investigator." In particular, this field does not dictate the time period: whether it represents sex at birth, sex at sample collection, or any other determined time point. Further, the descriptions for `F` and `M` suggest that this term can represent either biological sex, culture gender roles, or both. Thus, this field cannot be assumed to strictly represent biological sex. At present, the recommendation from the federation during our group discussion was to make this a singular field for each subject, as no one collected multiple values for sex—this is still open to feedback.

The following values are considered permissible values:

| Value | Long Name | Description |
|:-- | -- | -- |
| `U` | Unknown | Not known, not observed, not recorded, or refused. |
| `F` | Female | A person who belongs to the sex that normally produces ova. The term is used to indicate biological sex distinctions, or cultural gender role distinctions, or both. |
| `M` | Male | A person who belongs to the sex that normally produces sperm. The term is used to indicate biological sex distinctions, cultural gender role distinctions, or both. |
| `UNDIFFERENTIATED` | Intersex | A person (one of unisexual specimens) who is born with genitalia and/or secondary sexual characteristics of indeterminate sex, or which combine features of both sexes. |

### **`race`** 

**Formal Name: `caDSR CDE 2192199 v1.00` ([Link](https://cadsr.cancer.gov/onedata/dmdirect/NIH/NCI/CO/CDEDD?filter=CDEDD.ITEM_ID=2192199%20and%20ver_nr=1))**
 
This metadata element is defined by the caDSR as "The text for reporting information about race based on the Office of Management and Budget (OMB) categories.". Upon examination of the large number of projects using the term, it appears to be the preferred term for the general concept of race. This field was recommended to be represented as an array of multiple values by the federation during our group discussion.

| Value | Long Name | Description |
|:-- | -- | -- |
| `Not allowed to collect` | Not Allowed To Collect | An indicator that specifies that a collection event was not permitted. |
| `Native Hawaiian or other Pacific Islander` | Native Hawaiian or Other Pacific Islander | Denotes a person having origins in any of the original peoples of Hawaii, Guam, Samoa, or other Pacific Islands. The term covers particularly people who identify themselves as part-Hawaiian, Native Hawaiian, Guamanian or Chamorro, Carolinian, Samoan, Chuukese (Trukese), Fijian, Kosraean, Melanesian, Micronesian, Northern Mariana Islander, Palauan, Papua New Guinean, Pohnpeian, Polynesian, Solomon Islander, Tahitian, Tokelauan, Tongan, Yapese, or Pacific Islander, not specified. |
| `Not Reported` | Not Reported | Not provided or available. |
| `Unknown` | Unknown | Not known, not observed, not recorded, or refused. |
| `American Indian or Alaska Native` | American Indian or Alaska Native  | A person having origins in any of the original peoples of North and South America (including Central America) and who maintains tribal affiliation or community attachment. (OMB) |
| `Asian` | Asian | A person having origins in any of the original peoples of the Far East, Southeast Asia, or the Indian subcontinent, including for example, Cambodia, China, India, Japan, Korea, Malaysia, Pakistan, the Philippine Islands, Thailand, and Vietnam. (OMB) |
| `Black or African American` | Black or African American  | A person having origins in any of the Black racial groups of Africa. Terms such as "Haitian" or "Negro" can be used in addition to "Black or African American". (OMB) |
| `White` | White | Denotes person with European, Middle Eastern, or North African ancestral origin who identifies, or is identified, as White. |

### **`ethnicity`** 

**Formal Name: `caCSR CDE 2192217 v2.00` ([Link](https://cadsr.cancer.gov/onedata/dmdirect/NIH/NCI/CO/CDEDD?filter=CDEDD.ITEM_ID=2192217%20and%20ver_nr=2.0))**

This metadata element is defined by the caDSR as "The text for reporting information about ethnicity based on the Office of Management and Budget (OMB) categories." Upon examination of the large number of projects using the term, it appears to be the preferred term for the general concept of ethnicity.  At present, the recommendation from the federation during our group discussion was to make this a singular field for each subject, as no one collected multiple values for ethnicity and the options appeared to be mutually exclusive—this is still open to feedback.

| Value | Long Name | Description |
|:-- | -- | -- |
| `Not allowed to collect` | Not Allowed To Collect | An indicator that specifies that a collection event was not permitted. |
| `Hispanic or Latino` | Hispanic or Latino | A person of Cuban, Mexican, Puerto Rican, South or Central American, or other Spanish culture or origin, regardless of race. The term, "Spanish origin," can be used in addition to "Hispanic or Latino." (OMB) |
| `Not Hispanic or Latino` | Not Hispanic or Latino | A person not of Cuban, Mexican, Puerto Rican, South or Central American, or other Spanish culture or origin, regardless of race. |
| `Unknown` | Unknown | Not known, not observed, not recorded, or refused. |
| `Not reported` | Not Reported | Not provided or available. |


### **`identifiers`**

**Formal Name: `caDSR CDE 6380049 v1.00` ([Link](https://cadsr.cancer.gov/onedata/dmdirect/NIH/NCI/CO/CDEDD?filter=CDEDD.ITEM_ID=6380049%20and%20ver_nr=1))**

This metadata element is defined by the caDSR as "A unique subject identifier within a site and a study.". No permissible values are defined for this CDE.