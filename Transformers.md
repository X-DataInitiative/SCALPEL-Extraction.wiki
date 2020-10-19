The following section details every transformers, the list of ready to be transformed Events from them.

# Patients Transformer
This transformer provides filter patients by age, gender and death date.

# Trackloss Transformer
This transformer provides have events which take place after observation period.

| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | patientID | trackloss | "NA" | trackloss | 0.0 | start + 2 months | null(non used)

# BroadBladderCancer Transformer
This transformer provides have BroadBladderCancer events.

| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | patientID | outcome | "NA" | broad_bladder_cancer | 0.0 | start (ENT_DAT from MCO_C) | null(non used)

