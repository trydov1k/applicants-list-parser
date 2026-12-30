# Applicants List Parser

**English** · [Русский](README.ru.md)

I wrote this Python tool in my final year of school, in 11th grade. It was my first project on GitHub. I wanted to open one Excel workbook and find my position on the applicant lists for every program I had applied to.

The script combines CSV exports into one Excel workbook or creates a separate workbook for each university. Each study program gets its own worksheet. Enter an applicant ID to highlight the matching row in bold green text.

## Example

Suppose the `tables` folder contains `Math.csv` and `CS.csv`. Enter `0` when asked about grouping by university, then enter `2` for the number of programs. Type `Math` and `CS` on separate lines.

```text
tables/Math.csv ─┐                              ┌─ Math
                 ├─ readytables/AllDirections_ready.xlsx
tables/CS.csv ───┘                              └─ CS
```

Choose `1` and assign the programs to universities to get one `<university>_ready.xlsx` file per university in `readytables`.

## Input format

This archived version expects the admissions export layout used when the project was written. Download the lists separately. Input files must be UTF-8 `.csv` files with a header row and semicolon delimiters. Excel `.xlsx` files are output only.

Column order matters. [main.py](applicant-list-parser/main.py) reads fixed positions. Columns 1 and 2 contain integers, column 5 contains space-separated scores, column 6 contains extra points, column 7 is the status and column 8 is the numeric ID. Try this fictional data in both files.

```csv
rank;priority;unused;total;exams;extra;status;id
1;1;-;0;90 85 80;5;Active;1001
2;2;-;0;80 75 70;2;Active;1002
```

The first row totals `90 + 85 + 80 + 5 = 260`. The script preserves input order and skips rows marked «Конкурсная группа исключена».

## Run on Windows

Tested with Python 3.12 and openpyxl. Open PowerShell in the repository root and create a fresh environment.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

1. Copy the CSV files into `applicant-list-parser/tables`. Keep the `sampletables` and `readytables` directories in place.
2. Enter the application directory and run the script. It creates `settings.json` automatically. The prompts are in Russian.

```powershell
cd applicant-list-parser
..\.venv\Scripts\python.exe main.py
```

3. Enter `0` to keep the default input folder. Enter `1` at the next prompt and supply an ID such as `1002` to highlight a row, or enter `0` to keep the entire list without highlighting.
4. Choose the grouping mode as shown above. Open the output in `readytables`.

> When the ID matches, the output includes all preceding rows, the highlighted row and up to five rows after it. Settings persist in `settings.json`. Copy [settings.example.json](applicant-list-parser/settings.example.json) over `settings.json` to repeat setup. Keep your personal ID and real applicant data out of Git.
