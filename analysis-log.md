Calculations:

| Step | Tab | What I did | Formula (first cell) |
|---|---|---|---|
| 1 | Q1 | Counted women, EU-27, by field and year | `=SUMIFS(Data!$F:$F,Data!$A:$A,$A4,Data!$C:$C,"F",Data!$D:$D,"EU27_2020",Data!$E:$E,B$1)` |
| 2 | Q1 | Counted men | Same formula, with "M" |
| 3 | Q1 | Female share = women / (women + men) x 100 | `=B4/(B4+B16)*100` |
| 4 | Q1 | Highest and lowest share, 2014 and 2024 | `=MAX(B28:B37)`, `=MIN(B28:B37)`; column L for 2024 |
| 5 | Q1 | Change 2014-2024. Not for Services: no 2014 data | `=L28-B28` |
| 6 | Q2 | Rest of EU-27 = EU-27 - Italy, 2024 | SUMIFS for EU27_2020 minus SUMIFS for IT |
| 7 | Q2 | Shares and difference | `=D3/(D3+E3)*100`, `=B3/(B3+C3)*100`, `=F3-G3` |
| 8 | Q3 | STEM = F05 + F06 + F07 (same fields as Eurostat's STEM definition) | `=SUM(Q1!B8:B10)`, `=SUM(Q1!B20:B22)` |
| 9 | Q3 | STEM female share for each year | `=B3/(B3+B4)*100` |

Checks

| Check | Result |
|---|---|
| Total graduates: original CSV and cleaned file | Equal |
| Counts compared with a pivot table | Same |
| Yearly totals compared with the pivot table | Same |
| Shares turned back into counts | Difference 0 |
| Italy + rest of EU-27 = EU-27 | Difference 0 |
| One count found by filtering (F01, women, EU-27, 2014) | 299976 |
