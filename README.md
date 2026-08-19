# Spreadsheet-app-
HTML spreadsheet written by OpenAI ChatGPT

Created the self-contained HTML spreadsheet page:

Download ⁠￼versatile_javascript_spreadsheet.html⁠￼

Implemented:

* Excel-style addressing: A1, $A$1, $A1, A$1.
* Relative-reference adjustment during internal copy/paste.
* JavaScript formulas, e.g. =Math.sqrt(A1) + B1 * 2.
* Ranges, e.g. =SUM(A1:B20).
* Date/time functions through millisecond resolution.
* Date differences in months, weeks, days, hours, minutes, seconds, milliseconds.
* Date addition functions for each corresponding unit.
* Cell background and text colors.
* Left, center, and right justification.
* Bold and italic formatting.
* Formula bar and cell-address box.
* Multi-cell selection.
* Keyboard navigation and editing.
* JSON workbook save/load.
* Browser local-storage persistence.
* Dynamically expandable rows and columns.
* Circular-reference detection.
* Native JavaScript Math, Date, JSON, arrays, functions, ternaries, etc.
* No external libraries or network dependencies.

Example formulas:

=A1 + B1 * 2
=$A$1 * C5
=SUM(A1:A20)
=DATETIME(2026,8,18,13,12,30,250)
=MILLISECONDS(A1,B1)
=ADD_MONTHS(A1,6)
=WEEK(TODAY())
=DATE_FORMAT(NOW())

The JavaScript syntax was validated with Node. Because formulas intentionally execute JavaScript, workbook JSON files should be treated as executable content and loaded only from trusted sources.
