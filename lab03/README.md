# 953261 Lab 3 — Kad Café Online Menu (fetch + DOM)

|                |             |
| -------------- | ----------- |
| **Name**       | _Zong Muen_ |
| **Nickname**   | _Michael_   |
| **Student ID** | _692115507_ |
| **Section**    | 701         |

## How to run

```bash
cd lab03
npm run warmup   # Part B
npm test         # Part C (and Task 8)
npm start        # Part D — open http://localhost:3000   (stop with Ctrl + C)
npm run slow     # the API waits 2 s → you should see "Loading menu…"
npm run broken   # the API returns 500 → you should see your error message
```

## Screenshot

_Add a screenshot of your page with the weather line: save it as `screenshot.png` in lab03 and it shows here._

![My Kad Café page](screenshot.png)

## What I learned today

_Write 2–3 sentences in your own words: why does `fetch` need `await` twice? What does your page show while it waits, and when it fails?_

I learned that fetch() needs two awaits: one to wait for the server response and another to wait for the JSON data to be parsed. While the page is loading, it shows "Loading menu..." so the user knows something is happening. If the request fails, the page shows an error message instead of staying blank, and the weather section shows "Weather is not available right now."

## AI-use statement

_Did you use an AI tool in this lab? If yes, which one and for what. If no, write "No AI tools used."_

Tool: Copilot
For what: Explain async/await, fetch, Promise.all
