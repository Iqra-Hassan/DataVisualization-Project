Dataset: Eurostat, educ_uoe_grad02 (graduates by education level, sex and field of education). Filtered download: tertiary levels 5-8, fields F01-F10, EU-27 and Italy, females and males, 2014-2024.

Files:
- Original, never changed (v1): raw-data/educ_uoe_grad02_page_linear_2_0.csv
- Cleaned (v2, latest): cleaned-data/working-copy.xlsx

Key: sex = F (females), M (males). geo = EU27_2020 (EU-27 from 2020), IT (Italy). OBS_VALUE = number of graduates. OBS_FLAG = d (definition differs), p (provisional), "not available" (Eurostat shows ":"), "treated as missing (source: 0, d)" (Eurostat shows 0, which I treat as missing).

1. Cleaning plan (written before changing anything)

What I looked at: the columns, the number of rows, the zeros, the flags and possible duplicates in the original file. The data fit my questions: they give graduates by field, sex, place and year.

| Problem | Task (checklist item) | Priority |
|---|---|---|
| EU-27 Services 2014 (F and M) missing from the download: 438 rows instead of 440 | 4. NULL values | 1 |
| Italy Services 2015 is 0 (flag d), but every other year has graduates | 4. NULL values | 1 |
| 16 columns identical in every row, repeating another column, or empty | 1. Structure | 2 |
| Flags d (86 values) and p (20 values) | 3. Measuring conventions: keep and note | 3 |
| Possible duplicates | 8. Duplicates | 4 |

Checklist results (pill M5.02):

| # | Item | Result |
|---|---|---|
| 1 | Structure | One row per observation, one column per variable. Extra columns removed (step 1). |
| 2 | Type and format | All values are whole numbers. No change needed. |
| 3 | Measuring conventions | Counts of persons; no decimals, commas or dates. No change needed. |
| 4 | NULL values | 2 missing rows added (step 2). 2 zeros treated as missing (step 3). All missing values are now empty cells. |
| 5 | Multiple values in a cell | None. |
| 6 | Spelling and wording | Each code F01-F10 always has the same name. No change needed. |
| 7 | Disambiguation | Not needed: codes are unique. |
| 8 | Duplicates | Checked last: no duplicate rows. Nothing removed. |

2. Cleaning log

Files: v1 = raw-data/educ_uoe_grad02_page_linear_2_0.csv (never changed). 
v2 = cleaned-data/working-copy.xlsx (latest).

| Step | What changed | Rows or cells affected | File version (before → after) |
|---|---|---|---|
| 1 | 17 Dec 2026. Deleted 16 columns (STRUCTURE, STRUCTURE_ID, STRUCTURE_NAME, freq, Time frequency, unit, Unit of measure, isced11, ISCED 2011 name, Sex (full word), geo name, Time, Observation value, flag text, CONF_STATUS, Confidentiality status). Reason: same value in every row, repeats another column, or empty. Kept 7. | 16 columns; 438 rows unchanged | v1 → v2 |
| 2 | 17 Dec 2026. Added EU-27, Services (F10), 2014, F and M. Value empty, flag "not available". Reason: Eurostat shows ":" and leaves these rows out. | 2 rows; 438 → 440 | v1 → v2 |
| 3 | 19 Dec 2026. Italy, Services (F10), 2015, F and M: value 0 removed, cell left empty, flag "treated as missing (source: 0, d)". Reason: every other year has graduates, so a real zero is not believable. This is my decision; the source does not explain the zero. | 2 cells | v1 → v2 |

Steps 1 to 3 were made in one working copy. Intermediate states were not saved as separate files; they can be rebuilt from v1 by following steps 1 to 3 in order.

Totals after cleaning: 440 rows (10 fields × 11 years × 2 sexes × 2 places). Missing values: 4 empty cells, each explained in OBS_FLAG.

3. Before and after

| | Before (v1) | After (v2) |
|---|---|---|
| Columns | 23 | 7 |
| Data rows | 438 | 440 |
| Zeros in the values | 2 | 0 |
| Empty values, explained in OBS_FLAG | 0 | 4 |
| Values with flag d | 86 | 84 |
| Total number of graduates | same | same |

The total did not change, because the 2 removed values were 0 and the 2 added rows are empty. No charts were made before cleaning.
3. Limits of the data

- Missing: EU-27 Services 2014 and Italy Services 2015, both sexes. No values were estimated.
- Italy Services 2016 and 2017 are unusually low compared with the neighbouring years (males: 428 and 531, against 4,493 in 2014 and 5,786 in 2018). The cause is not known. They are kept as published, and they do not affect Q2 (2024) or Q3 (F05-F07).
- Change of method: ISCED-F 2013 was first used in the 2014/15 school year, so 2014 may compare less well. In the original file, 86 values are flagged d(definition differs) and 20 p (provisional, may be revised).
- Eurostat's metadata says that EU totals are sometimes estimated.
- Eurostat's metadata says that how many students receive more than one qualification differs between countries, so countries are not perfectly comparable.
