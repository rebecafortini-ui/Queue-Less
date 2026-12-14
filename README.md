# Queue-Less

Raya Zaidan, Omar Mira, Karma Abougabal, Youssef Badawy, Rakhshan Ahamad, Rebeca Fortini

Queue-Less is a virtual queue system for campus food places and any other business with a line. Customers see the waiting time at each place, join a queue without standing in it, check their position, and can pay for a **priority** place. There is always **one fair queue per business**: priority customers go ahead of regular ones, but never ahead of someone already being served, and regular customers who wait too long move up automatically.

---

## Features (user stories)

| # | As a… | I can… |
|---|---|---|
| US1 | Student | See all places sorted from shortest to longest wait |
| US2 | Student | Join a queue as a regular or priority customer and get a ticket, position and wait |
| US3 | Student | Check my ticket (the app remembers my last one) and cancel it |
| US4 | Staff | Serve the next customer in the correct order |
| US5 | Business | Limit priority places per hour, so regular customers are protected |
| T16 | Student | Tell the app how many free minutes I have and get the best place to go |

---

## How to run it

**Option 1: Google Colab (easiest)**
1. Open `Queue_Less_Group8.ipynb` in Google Colab.
2. Click **Runtime → Run all**.
3. The tests run first (they should end with `OK`), then the menu starts.
4. Type the number of an option: `1` waiting times · `2` join · `3` my ticket · `4` staff · `5` free time · `0` exit.

**Option 2: Terminal**
```bash
python queue_less.py
```
No extra libraries are needed: the program only uses Python's standard library (`time`, `unittest`, `collections`).

The demo always starts at **13:00** with the same example queues (Juan Valdez, Main Cafeteria, Five Guys, Honest Greens), so every user sees the same starting state.

---

## Data structures and algorithms

| What | Where in the code | Why we chose it | Complexity |
|---|---|---|---|
| **Min-heap** (our own implementation) | `MinHeap`, one per business | Always serves the smallest key `(rank, arrival)`: priority first, then who came first | push / pop **O(log n)** |
| **Hash tables** (Python dictionaries) | `QueueLess.businesses`, `QueueLess.tickets`, `slots_used` | Find a business, a ticket or the hourly priority count instantly | lookup **O(1)** |
| **Deque** with `maxlen=5` | `Business.times` | Keeps only the last 5 service times for a live wait estimate; old times drop out automatically | append **O(1)** |
| **Merge sort** | `merge_sort()` | Sorts businesses from shortest to longest wait | **O(n log n)** |
| **Greedy choice** | `best_place()` | Picks the first business (in sorted order) whose wait fits the user's free time | **O(n log n)** |
| **Lazy deletion** | `cancel()` | Cancelling only changes the ticket's status; the heap skips it when serving | **O(1)** |
| **Ageing** + heap rebuild | `Business.ageing()` | A regular customer waiting 20+ minutes gets rank 0, so nobody waits forever | **O(n)** |
| **Linear scan** | `Business.position()` | Counts waiting tickets with a smaller key | **O(n)** |

### How the serving order works
Each ticket has a key `(rank, arrival)`:
- `rank = 0` for priority customers (or regular customers moved up after 20 minutes), `rank = 1` for regular customers.
- `arrival` = 1, 2, 3… in order of joining.

The heap always serves the smallest key, so: **priority customers in the order they paid → then regular customers in the order they arrived.** Two people paying does not let the second one jump the first.

---

## Project structure

```
Queue-Less/
├── Queue_Less_Group8.ipynb   # main notebook: code, tests and outputs
├── queue_less.py             # the same program as a Python script
└── README.md
```

Inside the code:
1. `Ticket` and `MinHeap`: one place in a queue, and the heap that orders them
2. `merge_sort`: sorts businesses by wait
3. `Business`: one queue, wait estimate, hourly priority cap, ageing, position, serving
4. `QueueLess`: the whole system (join, status, cancel, best place)
5. Demo data and clock
6. Menu
7. Tests

---

## Tests

We wrote **15 unit tests** with `unittest`, covering normal, boundary and invalid cases. All of them pass.

- Serving order: priority first, then arrival order (including two paying customers)
- Serving an empty queue
- Positions, and cancelling (including cancelling the same ticket twice)
- Unknown and lower-case ticket IDs
- The hourly priority cap and the "next slots from" message
- The wait estimate (last 5 service times) and ignoring idle time
- Ageing at 19 and at 20 minutes
- Merge sort (normal, empty and one item) and the best-place choice
- The demo data

---

## Changes after the UX tests

We tested the prototype with 6 students and 2 people playing staff. The changes are marked `MEMO 4 CHANGE` in the code.

| Change | Problem it fixes |
|---|---|
| **C1** Choose a place by its code (JV, MC, FG, HG) | List numbers changed after re-sorting, so people joined the wrong queue |
| **C2** The app remembers your last ticket | People forgot their ticket ID |
| **C3** "Priority full" says when slots open again | People didn't know when they could buy priority |
| **C4** Tell customers when they moved up | Moving up without a reason felt random |

The full results are in our UX Tests Insights Report.

---

## Limitations and future improvements

- [ ] Finding a position is O(n); a very large venue would need an indexed structure.
- [ ] The priority cap counts clock hours (12:59 and 13:00 are different hours); a rolling 60-minute window would be fairer.
- [ ] The wait estimate does not include walking time.
- [ ] Explain on screen why a priority customer is 2nd and not 1st.
- [ ] Everything is stored in memory on one computer, and payments are simulated; a real version needs a database, a web/mobile app and real payments.

---
