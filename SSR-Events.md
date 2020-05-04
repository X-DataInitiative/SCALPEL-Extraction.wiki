# PMSI-SSR Events
The following describes all the available to extractions Events from PMSI-SSR table in SNDS. The link in the title redirects to the implementation of the Extractor. You can call that Extractor to get the Event.

## [CCAM Act during SSR stay](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/develop/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/events/acts/SsrActExtractor.scala#L8)
Values are coded in [CCAM](https://documentation-snds.health-data-hub.fr/glossaire/ccam.html) coding system.
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from SSR_C| ssr_ccam_act| Concatenation of ETA_NUM, RHA_NUM, RHS_NUM, year from SSR_C|CCAM_ACT from SSR_CCAM| 1.0 (non used)|EXE_SOI_DTD from SSR_C| null(non used)

## [CSARR Act during SSR stay](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/develop/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/events/acts/SsrActExtractor.scala#L28)
Values are coded in [CSARR](https://www.atih.sante.fr/sites/default/files/public/content/3302/csarr_2018.pdf) coding system.
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from SSR_C| ssr_csarr_act| Concatenation of ETA_NUM, RHA_NUM, RHS_NUM, year from SSR_C|CSARR_COD from SSR_CSARR| 1.0 (non used)|EXE_SOI_DTD from SSR_C| null(non used)

## [Main diagnosis during a SSR stay](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/714aa3ecc23455c97c6d2c04071a01050ea05d4d/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/events/diagnoses/SsrDiagnosisExtractor.scala#L15)
Values are coded in [CIM](https://documentation-snds.health-data-hub.fr/glossaire/cim.html)-10 coding system.
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from SSR_C| ssr_main_diagnosis| Concatenation of ETA_NUM, RHA_NUM, RHS_NUM, year from SSR_C|MOR_PRP from SSR_B| 1.0 (non used)|EXE_SOI_DTD from SSR_C| null(non used)

## [Linked diagnosis during a SSR stay](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/714aa3ecc23455c97c6d2c04071a01050ea05d4d/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/events/diagnoses/SsrDiagnosisExtractor.scala#L15)
Values are coded in [CIM](https://documentation-snds.health-data-hub.fr/glossaire/cim.html)-10 coding system.
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from SSR_C| ssr_linked_diagnosis| Concatenation of ETA_NUM, RHA_NUM, RHS_NUM, year from SSR_C|ETL_AFF from SSR_B| 1.0 (non used)|EXE_SOI_DTD from SSR_C| null(non used)

## [Associated diagnosis during a SSR stays](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/714aa3ecc23455c97c6d2c04071a01050ea05d4d/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/events/diagnoses/SsrDiagnosisExtractor.scala#L20)
Values are coded in [CIM](https://documentation-snds.health-data-hub.fr/glossaire/cim.html)-10 coding system.
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from SSR_C| ssr_associated_diagnosis| Concatenation of ETA_NUM, RHA_NUM, RHS_NUM, year from SSR_C|DGN_COD from SSR_D| 1.0 (non used)|EXE_SOI_DTD from SSR_C| null(non used)

## [Take over from Hospital to SSR stay purpose](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/714aa3ecc23455c97c6d2c04071a01050ea05d4d/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/events/diagnoses/SsrDiagnosisExtractor.scala#L30)
Values are coded in [CIM](https://documentation-snds.health-data-hub.fr/glossaire/cim.html)-10 coding system.
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from SSR_C| ssr_taking_over_purpose| Concatenation of ETA_NUM, RHA_NUM, RHS_NUM, year from SSR_C|FP_PEC from SSR_B| 1.0 (non used)|EXE_SOI_DTD from SSR_C| null(non used)

## [SSR stay](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/714aa3ecc23455c97c6d2c04071a01050ea05d4d/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/events/hospitalstays/SsrHospitalStaysExtractor.scala#L12)
Values are coded in [CIM](https://documentation-snds.health-data-hub.fr/glossaire/cim.html)-10 coding system.
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from SSR_C| ssr_hospital_stay| Concatenation of ETA_NUM, RHA_NUM, year from SSR_C|FP_PEC from SSR_B| 1.0 (non used)|EXE_SOI_DTD from SSR_C| EXE_SOI_DTF from SSR_C