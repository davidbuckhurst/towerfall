# towerfall

Championship page for our Towerfall nights: a countdown to the next
championship, the archers each player has picked, and previous winners.

Published with GitHub Pages straight from the `main` branch: push and it goes live.

## Files

- `index.html`: the page
- `images/`: one cartoon portrait per archer

## Changing the page

All the data is in the script near the bottom of `index.html`:

- Player or team: edit the `players` list, e.g. `player: "David", team: "North"`.
- Countdown: change `target` (it is in UTC; UK winter time is the same).
- Winners: edit the `winners` list.

## Previewing locally

```bash
python3 -m http.server 8000
```

then open http://localhost:8000.
