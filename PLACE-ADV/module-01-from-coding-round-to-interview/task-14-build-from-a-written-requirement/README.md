# Task 14 — Build from a written requirement: library desk

Goal: build a small program alone from a written requirement, with a README that another person can follow.

You will practise:

- Turning a requirement into functions

- Testing the limits of a rule

Before you start:

- Time: 90 minutes, until tea. Open this task and select Start task. AxTutor may help with ideas, but you must be able to explain each line.

Steps:

1. Read the requirement. A college library lends a book for 14 days. After that the fine is Rs 2 for each day late, and never more than Rs 100 for a book. A book that is not back yet is counted up to today.

2. Copy the data `LOANS` and `TODAY` from Library desk on the kit page. Each loan is member, book, day taken and day returned. `None` means that the book is not back.

3. Write `fine(day_out, day_back)`. Try it on paper first: day 1 to 15, day 1 to 16 and day 1 to 90 give 0, 2 and 100.

4. Write `member_total(loans, member, today)`. It returns all the fines of one member.

5. Write `report(loans, today)`. It returns one line for each member, in order of name, such as `Anu: fine Rs 26, books out 0`. Print the lines.

6. Compare your report with the one on the kit page.

7. Say what happens for a member with no loans. Add two checks of your own.

8. On GitHub, in this task's folder, create `app.py`, `OUTPUT.md` and `README.md`. The README says what the program does, how to run it, and one decision you made.

9. Select Submit to AxReview. Read the feedback over tea.

Done when:

- The report matches the kit page

- The three files are in this task's folder and you submitted to AxReview

Stuck?

- `None` breaks your sum? Use today when the book is not back.

- The fine is 2 too much? A book may stay 14 days: day 1 to day 15 is not late.

Save everything for this task in this task's folder, shown in the task drawer under Put this task in. AxReview reads only the files in that folder.

## What this task asks for

A small program that one student built alone. `app.py` works out library fines and prints a report for each member. `OUTPUT.md` shows the report and `README.md` explains the program.

## Files to hand in

- `app.py`
- `OUTPUT.md`
- `README.md`

## What AxReview checks

AxReview reads the files you commit in this folder and checks each point below. It does not run your code.

### Needed to pass

- [ ] `fine(day_out, day_back)` gives 0 for up to 14 days, then Rs 2 for each day late, and never more than 100.
- [ ] `member_total` adds all the fines of one member, and a book that is not back yet is counted up to today.
- [ ] `OUTPUT.md` shows a report with one line for each member that fits the code.

### Also checked

- [ ] `report` gives the members in order of name, each with the fine and the number of books that are still out.
- [ ] The program has at least two checks by the student, such as day 15, day 16 or the limit of Rs 100.
- [ ] `README.md` says what the program does, how to run it and one decision the student made.
- [ ] The rule of the fine is written in one place only.

### Make sure

- With the sample data and today = 95 the fines are Anu 26, Basil 8, Chitra 100 and Deepak 8. Basil and Deepak have one book out each.
- `fine(1, 15)` is 0, `fine(1, 16)` is 2 and `fine(1, 90)` is 100.
