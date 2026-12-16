Cleaning log. Started 15 December 2026.
Raw data: raw-data/educ_uoe_grad02_page_linear_2_0.csv, unchanged. All changes below were made in a working copy (working-copy.xlsx).

Key: sex = F (females) or M (males); geo = EU27_2020 (EU-27 from 2020) or IT (Italy); OBS_FLAG = d (definition differs), p (provisional); OBS_VALUE = number of graduates.


17 December 2026. Deleted 16 columns from the working copy (STRUCTURE, STRUCTURE_ID, STRUCTURE_NAME, freq, Time frequency, unit, Unit of measure, isced11, ISCED 2011 name, Sex (full word), geo name, Time, Observation value, flag text, CONF_STATUS, Confidentiality status). Reason: they hold the same value in every row, repeat another column, or are empty. Kept 7 columns: iscedf13, field name, sex (F, M), geo, TIME_PERIOD, OBS_VALUE, OBS_FLAG. Rows unchanged: 438.

17 December 2026. Added 2 rows: EU-27, Services (F10), 2014, females and males. Eurostat shows ":" (not available) for these values and leaves them out of the download. The value is left empty and OBS_FLAG says "not available". Rows: 438 + 2 = 440 data rows (441 with the header).

Italy, Services (F10), 2015 is 0 in the source (flag d), which is probably not a real zero. It is kept unchanged and is not used in the answers.
