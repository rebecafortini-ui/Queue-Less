# Queue-Less

Queue-Less is a virtual queue app for campus food places. You can see the wait at each place, join a queue without standing in it, check your position, and pay for a priority place. Each business keeps one fair queue: priority customers go first, then everyone else in the order they arrived.

Made by Group 8 (Raya Zaidan, Omar Mira, Karma Abougabal, Youssef Badawy, Rakhshan Ahamad, Rebeca Fortini) for the Algorithms & Data Structures course at IE University.

## How it works
- **Min-heap**: decides who is served next (priority first, then arrival order)
- **Dictionaries (hash tables)**: find businesses and tickets instantly
- **Deque**: keeps the last 5 service times to estimate the wait
- **Merge sort**: sorts places from shortest to longest wait
- **Ageing**: regular customers who wait 20+ minutes move up

## How to run
1. Open `Queue_Less_Group8.ipynb` in Google Colab
2. Click **Runtime → Run all**
3. The tests run first (they should say `OK`), then the menu starts
4. Type an option: `1` waiting times, `2` join, `3` my ticket, `4` staff, `5` free time, `0` exit

Or run `python queue_less.py` in a terminal. No extra libraries are needed.

## Usage
| Option | What it does |
|---|---|
| `1` Waiting times | Shows every place, sorted from shortest to longest wait |
| `2` Join | Type a place code (JV, MC, FG, HG), your name, and **R** (regular) or **P** (priority). You get a ticket, your position and your wait |
| `3` My ticket | Press Enter to check your last ticket, then **C** to cancel or **B** to go back |
| `4` Staff | Type a place code to serve the next customer |
| `5` Free time | Type your free minutes (5, 10, 15, 20 or 30) and the app suggests where to go |
| `0` Exit | Closes the app |

Example:
```
=== QUEUE-LESS ===  1 Waiting times | 2 Join | 3 My ticket | 4 Staff | 5 Free time | 0 Exit
> 1

  Code  Business          In queue  Wait
  JV    Juan Valdez           2    3 min
  MC    Main Cafeteria        4    8 min
  FG    Five Guys             6   15 min
  HG    Honest Greens         8   24 min

> 2
  (the same list is shown again)
Business code: FG
Your name: Raya
[R]egular or [P]riority? R
  Ticket FG-021 (REGULAR) - position 7 of 7 - about 18 min
```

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


## Further improvements
- Use a rolling 60-minute window for the priority limit
- Add walking time to the wait estimate
- Save data in a database and build a real mobile app with payments


## Limitations and future improvements

-  Finding a position is O(n); a very large venue would need an indexed structure.
- The priority cap counts clock hours (12:59 and 13:00 are different hours); a rolling 60-minute window would be fairer.
- The wait estimate does not include walking time.
- Explain on screen why a priority customer is 2nd and not 1st.
- Everything is stored in memory on one computer, and payments are simulated; a real version needs a database, a web/mobile app and real payments.

---
