# PMSI-HAD Events
The following describes all the available to extractions Events from PMSI-HAD table in SNDS. The link in the title redirects to the implementation of the Extractor. You can call that Extractor to get the Event.

## [CCAM Act during a HAD dispensation](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/714aa3ecc23455c97c6d2c04071a01050ea05d4d/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/events/acts/HadCcamActExtractor.scala#L8)
Values are coded in [CCAM](https://documentation-snds.health-data-hub.fr/glossaire/ccam.html) coding system.
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from HAD_C| had_ccam_act| Concatenation of ETA_NUM_EPMSI, RHAD_NUM, and year from HAD_C|CCAM_COD from HAD_A| 1.0 (non used)|EXE_SOI_DTD from HAD_C| null(non used)

## [Main diagnosis during a HAD stay](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/714aa3ecc23455c97c6d2c04071a01050ea05d4d/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/events/diagnoses/HadDiagnosisExtractor.scala#L10)
Values are coded in [CIM](https://documentation-snds.health-data-hub.fr/glossaire/cim.html)-10 coding system.
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from HAD_C| had_main_diagnosis| Concatenation of ETA_NUM_EPMSI, RHAD_NUM, and year from HAD_C|DGN_PAL from HAD_B| 1.0 (non used)|EXE_SOI_DTD from HAD_C| null(non used)

## [Associated diagnosis during a HAD stay](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/714aa3ecc23455c97c6d2c04071a01050ea05d4d/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/events/diagnoses/HadDiagnosisExtractor.scala#L18)
Values are coded in [CIM](https://documentation-snds.health-data-hub.fr/glossaire/cim.html)-10 coding system.
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from HAD_C| had_associated_diagnosis| Concatenation of ETA_NUM_EPMSI, RHAD_NUM, and year from HAD_C|DGN_ASS from HAD_D| 1.0 (non used)|EXE_SOI_DTD from HAD_C| null(non used)

## [Main take over reason from an hospitalisation](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/714aa3ecc23455c97c6d2c04071a01050ea05d4d/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/events/takeoverreasons/HadTakeOverReasonExtractor.scala#L11)
Values are coded in a referential [here](https://github.com/indsante/synthetic-snds/blob/master/nomenclatures/ATIH/IR_HAD_PEC_PAL.csv).
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from HAD_C| had_main_take_over_reason| Concatenation of ETA_NUM_EPMSI, RHAD_NUM, and year from HAD_C|PEC_PAL from HAD_B| 1.0 (non used)|EXE_SOI_DTD from HAD_C| null(non used)

## [Associated take over reason from an hospitalisation](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/714aa3ecc23455c97c6d2c04071a01050ea05d4d/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/events/takeoverreasons/HadTakeOverReasonExtractor.scala#L22)
Values are coded in a referential [here](https://github.com/indsante/synthetic-snds/blob/master/nomenclatures/ATIH/IR_HAD_PEC_PAL.csv).
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from HAD_C| had_associated_take_over_reason| Concatenation of ETA_NUM_EPMSI, RHAD_NUM, and year from HAD_C|PEC_ASS from HAD_B| 1.0 (non used)|EXE_SOI_DTD from HAD_C| null(non used)