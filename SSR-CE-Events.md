# SSR ACE
External activities of hospitals are details in this [page](https://documentation-snds.health-data-hub.fr/fiches/actes_consult_externes.html#que-regroupent-les-actes-et-consultations-externes).

This page list all extractable Events from the SSR-CE source in SNDS.

## [CCAM Act from SSR ACE](https://github.com/X-DataInitiative/SCALPEL-Extraction/blob/develop/src/main/scala/fr/polytechnique/cmap/cnam/etl/extractors/acts/SsrCeActExtractor.scala#L10)
Values are coded in [CCAM](https://documentation-snds.health-data-hub.fr/glossaire/ccam.html) coding system.
| Event field           | PatientID     | category     | groupID      | value        | weight     | start       | end       |
| --------------------- | ------------- | -------------|------------- |------------- |------------|-------------|-------------| 
| Mapping               | NUM_ENQ from SSR_CSTC| ssr_ccam_act| ACE |CCAM_COD from SSR_FMSTC| 1.0 (non used)|EXE_SOI_DTD from SSR_CSTC| null(non used)