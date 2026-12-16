# Task 06 — Coding round 1

Goal: solve three problems in one hour, as in a real coding round.

You will practise:

- Choosing the order of the problems

- Testing your own code under time

Before you start:

- Time: 60 minutes: 50 for the problems and 10 to save and submit. No AxTutor, no searching, no talking.

- Open this task and select Start task. Read all three problems before you write code.

Steps:

1. Notice board letters (Easy). Write `can_build(note, letters)`. You have a box of letters. Return True when you can make the note from the box, using each letter once. Examples: `can_build("tea", "eat")` gives `True`; `can_build("aa", "ab")` gives `False`; `can_build("", "x")` gives `True`.

2. Buy once, sell once (Easy). Write `best_profit(prices)`. The list holds the price of a share on each day. Buy on one day and sell on a later day. Return the best profit, or 0 when no sale makes money. Examples: `best_profit([7, 1, 5, 3, 6, 4])` gives `5`; `best_profit([7, 6, 4])` gives `0`; `best_profit([])` gives `0`.

3. Two baskets (Medium). Write `two_kinds(fruits)`. Trees stand in a row and each number is a kind of fruit. You have two baskets, one kind in each. Pick from trees next to each other. Return the most trees you can pick from. Examples: `two_kinds([1, 2, 1, 2, 3])` gives `4`; `two_kinds([3, 3, 3])` gives `3`; `two_kinds([1, 2, 3, 2, 2])` gives `4`.

4. Write all three in one program. Under the functions, print the result of each example and of one more case of your own for each function.

5. When 50 minutes are over, stop. Select Copy output.

6. On GitHub, open this task's folder (the drawer shows it under Put this task in). Create `round1.py` with your code and `OUTPUT.md` with the output.

7. Not finished? Put what you have, and write in `OUTPUT.md` what is missing.

8. Select Submit to AxReview.

Done when:

- `round1.py` and `OUTPUT.md` are in this task's folder on GitHub

- You submitted to AxReview

Stuck?

- Ten minutes on one problem with no progress? Go to the next one and come back.

- A slow answer that works is better than a fast one that does not.

Save everything for this task in this task's folder, shown in the task drawer under Put this task in. AxReview reads only the files in that folder.

## What this task asks for

A timed round of 50 minutes with three Python problems. `round1.py` holds the functions `can_build`, `best_profit` and `two_kinds`, and `OUTPUT.md` shows real runs. `EXPLAIN.md` is added later, in task 7.

## Files to hand in

- `round1.py`
- `OUTPUT.md`

## What AxReview checks

AxReview reads the files you commit in this folder and checks each point below. It does not run your code.

### Needed to pass

- [ ] `round1.py` has at least two of the three functions `can_build(note, letters)`, `best_profit(prices)` and `two_kinds(fruits)`, and by reading them they return the right results for the examples in the brief.
- [ ] `OUTPUT.md` shows output of real runs that fits the code.

### Also checked

- [ ] All three functions are there and are right for the examples.
- [ ] The functions are safe with an empty input.
- [ ] `best_profit` goes through the prices once and does not compare every pair of days.
- [ ] `OUTPUT.md` shows at least one case for a function that is not an example from the brief.

### Make sure

- Examples: `can_build("tea", "eat")` is True, `can_build("aa", "ab")` is False, `best_profit([7, 1, 5, 3, 6, 4])` is 5, `best_profit([7, 6, 4])` is 0, `two_kinds([1, 2, 1, 2, 3])` is 4 and `two_kinds([1, 2, 3, 2, 2])` is 4.
- `EXPLAIN.md` is added in task 7. Do not ask for it in the first review.
