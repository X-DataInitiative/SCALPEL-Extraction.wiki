# Patients
The following describes all the available to extractions Patients.

## Patients in DCIR
| Patient field           | PatientID     | gender     | birthDate      | deathDate        |
| --------------------- | ------------- | -------------|------------- |------------- |
| Mapping               | NUM_ENQ from ER_PRS_F| BEN_SEX_COD from ER_PRS_F | BEN_NAI_ANN from ER_PRS_F | BEN_DCD_DTE from ER_PRS_F |

#### gender algorithm
The average rounded up of genders for each patient (gender =! 9)

#### birthDate algorithm
After selecting the data, the next step is to group by patientId and age, because we need to estimate the birthDate and we use min(eventDate) and max(eventDate) for each age to achieve that.

Then we aggregate again by taking the mean between the closest dates where the age changed.
For example, if the patient was 60yo when an event happened on Apr/2010 and he was 61yo when
another event happened on Jun/2010, we calculate the mean and estimate his birthday as
being in May of the year found

#### deathDate algorithm
Minimum of deathDate for each patient (gender =! 9)

## Patients in IR_BEN_R
| Patient field           | PatientID     | gender     | birthDate      | deathDate        |
| --------------------- | ------------- | -------------|------------- |------------- |
| Mapping               | NUM_ENQ | BEN_SEX_COD | BEN_NAI_MOI-BEN_NAI_ANN | BEN_DCD_DTE |

#### deathDate algorithm
Minimum of deathDate for each patient

## Patients in MCO
| Patient field           | PatientID     | gender     | birthDate      | deathDate        |
| --------------------- | ------------- | -------------|------------- |------------- |
| Mapping               | NUM_ENQ from MCO_B| null | null | SOR_MOI-SOR_ANN from MCO_B |

#### deathDate algorithm
Minimum of deathDate for each patient when SOR_MOD = 9 (deathCode)

## Patients in MCO_CE
| Patient field           | PatientID     | gender     | birthDate      | deathDate        |
| --------------------- | ------------- | -------------|------------- |------------- |
| Mapping               | NUM_ENQ from MCO_CSTC | COD_SEX from MCO_FASTC | EXE_SOI_DTD - AGE_ANN from MCO_FASTC | null |

#### gender algorithm
The average rounded up of genders for each patient (gender =! 9)

#### birthDate algorithm
After selecting the data, the next step is to group by patientId and age, because we need to estimate the birthDate and we use min(eventDate) and max(eventDate) for each age to achieve that.

Then we aggregate again by taking the mean between the closest dates where the age changed.
For example, if the patient was 60yo when an event happened on Apr/2010 and he was 61yo when
another event happened on Jun/2010, we calculate the mean and estimate his birthday as
being in May of the year found

## Patients in HAD
| Patient field           | PatientID     | gender     | birthDate      | deathDate        |
| --------------------- | ------------- | -------------|------------- |------------- |
| Mapping               | NUM_ENQ from HAD_C| null | null | SOR_MOI-SOR_ANN from HAD_B |

#### deathDate algorithm
Minimum of deathDate for each patient when SOR_MOD = 9 (deathCode)

## Table final of Patients

Before add MCO_CE : Filter birthDate != null, -1, 0, 1, 1600 

| Patient field           | PatientID     | gender     | birthDate      | deathDate        |
| --------------------- | ------------- | -------------|------------- |------------- |
| Mapping               | DCIR if null IR_BEN_R if null MCO if null MCO_CE | IR_BEN_R if null DCIR if null MCO_CE | IR_BEN_R if null DCIR if null MCO_CE | IR_BEN_R if null DCIR if null MCO if null MCO_CE |

Filter : PatientID =! null and gender != null and birthDate != null


