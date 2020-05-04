#  IR_IMB_R-Events

 IR_IMB_R is a referential in the SNDS that lists long term pathologies. 

## [Long term Diagnosis](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/714aa3ecc23455c97c6d2c04071a01050ea05d4d/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/events/diagnoses/ImbCimDiagnosisExtractor.scala#L13)
Values are coded in [CIM](https://documentation-snds.health-data-hub.fr/glossaire/cim.html)-10 coding system.
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from IR_IMB_R|imb_diagnosis|"NA"(not used)|MED_MTF_COD from IR_IMB_R, if MED_NCL_IDT=="CIM-10"| 1.0 (non used)|IMB_ALD_DTD from IR_IMB_R|IMB_ALD_DTF from IMB_ALD_DTF

## END 
The `End` date of the ALD is not always written. It can take the value 1600-01-01 which corresponds to a None value (not set) that we convert to None.