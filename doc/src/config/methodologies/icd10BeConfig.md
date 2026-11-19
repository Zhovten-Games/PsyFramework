# Belarusian ICD-10 configuration

`src/config/methodologies/icd10BeConfig.js` exports `icd10BeConfig`, the Belarusian presentation of the existing `icd10Config` screening model. The methodology registry selects it for `be`.

The module adds Belarusian category names, questions, label names and category guidance. It preserves ICD-10 identifiers, category and question order, scoring flags, diagnostic criteria and all existing translations. Missing Belarusian text fails during configuration construction instead of silently displaying another language.

The locale mapping describes this project's configuration. It does not establish a national clinical standard or turn the screening tool into a diagnosis. `tests/scoring.test.mjs` checks complete text coverage and scoring parity with the existing ICD-10 configuration.
