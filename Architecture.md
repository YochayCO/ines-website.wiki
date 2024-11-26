# Architecture:
## Data from tables:
- [ ] **Labels** are inferred from SPSS and are inserted to survey meta json using the labels script that is survey-centered
- [ ] **Weights** always start with `w{num}_` or `weight{num}_`, while no other type of variable starts this way. Exist only in the last 2-3 surveys. Might be added later for previous surveys as well.
- [ ] `Type` + `Scale` of each question will be computed: **Type=Category**, **Scale=Set(column_data)**.
- [ ] **Special values**: Any **space between results** implies special values (the larger numbers)

## INES working file:
- [ ] Determines which questions are **demographic**

## General survey meta file (To be created)
- [ ] In a meta file, for each survey I will create an item with their **title**, **file name** (in wordpress) and their **nickname** (in INES-wf)