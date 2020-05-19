# Patients
The following describes all the available to extractions Patients.

## [Patients in DCIR]
| Patient field           | PatientID     | gender     | birthDate      | deathDate        |
| --------------------- | ------------- | -------------|------------- |------------- |
| Mapping               | NUM_ENQ from ER_PRS_F| BEN_SEX_COD from ER_PRS_F | BEN_NAI_ANN from ER_PRS_F | BEN_DCD_DTE from ER_PRS_F |

#### gender algorithm
The average rounded up of genders for each patient

#### birthDate algorithm
After selecting the data, the next step is to group by patientId and age, because we need to estimate the birthDate and we use min(eventDate) and max(eventDate) for each age to achieve that.

Then we aggregate again by taking the mean between the closest dates where the age changed.
For example, if the patient was 60yo when an event happened on Apr/2010 and he was 61yo when
another event happened on Jun/2010, we calculate the mean and estimate his birthday as
being in May of the year found

#### deathDate algorithm
Minimum of deathDate for each patient
