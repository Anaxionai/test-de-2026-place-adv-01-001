# Task 12 — Coding round 2

Goal: solve two Python problems and one SQL question in one hour.

You will practise:

- Seeing which pattern a problem needs

- Changing between Python and SQL under time

Before you start:

- Time: 60 minutes: 50 for the problems and 10 to save and submit. No AxTutor, no searching, no talking.

- Open this task and select Start task. Read all three before you write code.

Steps:

1. Python. Deepest box (Easy). Write `deepest(items)`. A list can hold numbers and other lists. Return how many lists deep it goes. A list with no list inside has depth 1. Examples: `deepest([1, [2, [3]], [4]])` gives `3`; `deepest([])` gives `1`; `deepest([[], 7])` gives `2`.

2. Python. Lab bookings (Medium). Write `merge_slots(slots)`. Each slot is `[start, end]`, in any order. Join the slots that overlap or touch, and return them in order. Examples: `merge_slots([[13, 14], [9, 11], [10, 12]])` gives `[[9, 12], [13, 14]]`; `merge_slots([[1, 2], [2, 3]])` gives `[[1, 3]]`; `merge_slots([[1, 9], [2, 3]])` gives `[[1, 9]]`.

3. SQL, on the sample tables. Gap to the best (Medium). For every result with a score, show the course title, the student's name, the score and how far it is from the best score of that course. Order by title, then by the gap from small to large, then by name. You get 10 rows.

4. In Python, print the result of each example and of one more case of your own for each function.

5. When 50 minutes are over, stop. Copy the output of both programs.

6. On GitHub, in this task's folder, create `round2.py`, `round2.sql` and `OUTPUT.md` with both outputs.

7. Not finished? Put what you have, and write in `OUTPUT.md` what is missing.

8. Select Submit to AxReview.

Done when:

- The three files are in this task's folder on GitHub

- You submitted to AxReview

Stuck?

- No idea which pattern? Ask: is something inside itself, is it a stretch, is it sorted, or do I look something up?

- For SQL, start with the JOIN alone. Add the new column last.

Save everything for this task in this task's folder, shown in the task drawer under Put this task in. AxReview reads only the files in that folder.

## What this task asks for

A timed round of 50 minutes with two Python problems and one SQL question. `round2.py` holds `deepest` and `merge_slots`, `round2.sql` holds one query on the tables students, courses and enrollments, and `OUTPUT.md` shows real runs of both.

## Files to hand in

- `round2.py`
- `round2.sql`
- `OUTPUT.md`

## What AxReview checks

AxReview reads the files you commit in this folder and checks each point below. It does not run your code.

### Needed to pass

- [ ] At least two of these three are there and right by reading them: the function `deepest(items)`, the function `merge_slots(slots)`, and the SQL query.
- [ ] `OUTPUT.md` shows output of real runs that fits the code.

### Also checked

- [ ] `deepest` calls itself, or uses another method that works for any depth, and gives 1 for an empty list.
- [ ] `merge_slots` sorts the slots or works for any order, and joins slots that only touch, such as 1 to 2 and 2 to 3.
- [ ] The query shows the title, the name, the score and the gap to the best score of the same course, and leaves out results with no score.
- [ ] `OUTPUT.md` shows at least one case that is not an example from the brief.

### Make sure

- Examples: `deepest([1, [2, [3]], [4]])` is 3, `merge_slots([[13, 14], [9, 11], [10, 12]])` is `[[9, 12], [13, 14]]`, and the best student of each course has gap 0.
