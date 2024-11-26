# Architecture:
## Data from tables:
- [ ] **questionId** is the id of the question (like `v52a`). Unique for each question in a survey, but not for all questions together.
- [ ] **Labels** are inferred from SPSS and are inserted to survey meta json using the labels script that is survey-centered
- [ ] **Weights** always start with `w{num}_` or `weight{num}_`, while no other type of variable starts this way. Exist only in the last 2-3 surveys. Might be added later for previous surveys as well.
- [ ] `Type` + `Scale` of each question will be computed: **Type=Category**, **Scale=Set(column_data)**.
- [ ] **Special values**: Any **space between results** implies special values (the larger numbers)

## INES working file:
- [ ] Determines which questions are **demographic**
- [ ] Determines connection of questions between different surveys

## General survey meta file (To be created)
- [ ] In a meta file, for each survey I will create an item with their **title**, **file name** (in wordpress) and their **nickname** (in INES-wf)
- [ ] Add manually a list of columns to ignore


The app will use the data in the following way:
* Labels: the question description - used as parameter name (x.description), shown in search bar and in survey.
* Weights: computation of data. Computation is live, depends on `survey + question`
* Type: Ignored for now - but mostly should aid in determining graph colors and answer label presentation.
* Scale: Differentiating between special values and actual scale
* Special values: user should be able to toggle them on/off from visualization
* Demography: Can be shown only in x param. Highlight their difference.
* questionId: Connect between surveys for viewing multi-survey questions
* Ignored columns: Anything that is not a question.
* Survey title - shown in survey selection
* Survey file name - used to fetch file from wordpress
* Survey nickname - used to find correct column in INES-wf