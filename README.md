# Emergency Board Game Tools

Keep score for Ganz schön clever, roll a set of dice or manage the card
piles for Welcome To. The tools run in the browser.

## Keep score

Open the [calculator](http://localhost:8000/), enter a name and choose
**Add player**. Enter each player's five colour scores and fox count.
Each fox adds the lowest of the five scores to the total.

For example, scores of 12, 8, 15, 10 and 5 add up to 50. Two foxes add
another 10, giving a total of **60**. A colour left at zero makes each fox
worth zero.

**Reset Game** clears scores and keeps the players. **Remove Players**
clears the list too. The browser remembers player names locally, so record
the final scores before reloading the page.

## Run locally

Install Node.js and npm, then run these commands from the repository root.

```sh
npm ci
npm run develop
```

Gatsby serves the calculator on port 8000 by default. The other pages are
[Dice](http://localhost:8000/dice/), including the silver plate, and
[Welcome To](http://localhost:8000/welcome/), where you can change city
plans, reset cards and undo a draw.

To preview a production build, run `npm run build` followed by
`npm run serve`. Gatsby writes the generated site to `public/`.
