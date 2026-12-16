# Task 15 — Change your own code: renewed books

Goal: add one new rule to your own program without breaking the old ones.

You will practise:

- Finding the smallest change

- Checking that the old results are still right

Before you start:

- Time: 45 minutes. Open this task and select Start task.

Steps:

1. Read the new rule. A member can renew a book once. A renewed book may stay 14 days more, so 28 days in all.

2. Copy the list `RENEWED` from Library desk on the kit page. Each item is member and book.

3. Before you write code, say which function must change and which must stay the same.

4. Make the change. Compare the new report with the one on the kit page.

5. Run the program with `RENEWED = []`. The report must be the same as in task 14. This is how you prove that nothing broke.

6. On GitHub, in the folder of this task, create `app.py` with the new version and `OUTPUT.md` with both reports.

7. Create `CHANGES.md` with three lines: what changed, why there, and how you checked the old results.

8. Select Submit to AxReview.

Done when:

- Both reports match the kit page

- The three files are in this task's folder and you submitted to AxReview

Stuck?

- You changed many lines? Go back. One more value in one place is enough.

- Copying the whole `fine` function for renewed books means that the next change must be made twice.

Save everything for this task in this task's folder, shown in the task drawer under Put this task in. AxReview reads only the files in that folder.

## What this task asks for

The library program of the task before, with one new rule: a renewed book may stay 28 days. `OUTPUT.md` shows the report with and without renewed books, and `CHANGES.md` explains the change.

## Files to hand in

- `app.py`
- `OUTPUT.md`
- `CHANGES.md`

## What AxReview checks

AxReview reads the files you commit in this folder and checks each point below. It does not run your code.

### Needed to pass

- [ ] A book in the renewed list may stay 28 days before the fine starts, and every other book still 14 days.
- [ ] `OUTPUT.md` shows the report with the renewed books.

### Also checked

- [ ] `OUTPUT.md` also shows the report with no renewed books, the same as in the task before.
- [ ] The rule of the fine is still written in one place only, and not copied for renewed books.
- [ ] `CHANGES.md` says what changed, why there, and how the student checked the old results.

### Make sure

- With the renewed books Maths 2 (Basil) and Networks (Deepak) the fines are Anu 26, Basil 0, Chitra 100 and Deepak 0.
