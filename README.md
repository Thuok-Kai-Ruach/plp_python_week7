# Week 7 Assignment: My Notes & The Report Builder

## Project Files

- **my_notes.py** – Writes, appends, reads and counts notes in a text file.
- **my_notes.txt** – Stores the four notes created by the Python program.
- **report_builder.py** – Reads learner information from a CSV file and generates a report.
- **hubs.csv** – Contains learner names, hub names and scores.
- **report.txt** – Contains the generated learner report, including total learners, passes, failures and average score.
- **README.md** – Describes the assignment and its files.

## Question: What would happen if you changed "a" to "w" in Question 1?

Changing `"a"` to `"w"` would erase the first three notes before writing the fourth note. The file would contain only "I added this later" instead of all four notes because `"w"` overwrites existing content.
