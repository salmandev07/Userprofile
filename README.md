# Profile Cards

A form that becomes a shareable profile card. The Express server tidies and checks what people type, stores each profile and builds every card page as safe HTML.

**Live app:** https://profile-cards-hij8.onrender.com

**Built for:** Workora Full Stack Development, Task 2 (User Profile Card Generator)

![Screenshot of the app](screenshot.jpeg)

## What it does

- A live preview while you type
- Server-side checks with a message next to each field
- Tidy names and skill lists (no repeats, no stray spaces)
- Every card gets its own page, built on the server, safe against HTML in the form
- Copy a card link to share it
- Recently made cards listed on the home page

## How it works

1. The browser sends the form as JSON to `POST /api/profiles`.
2. The server cleans every value (spaces, control characters, skill lists) and validates it against the field rules below.
3. Valid profiles are saved to a small JSON-file database (`data/profiles.json`) with an id, a unique slug, initials and a colour.
4. The card page at `/p/:slug` is rendered on the server from that saved record, with every user value passed through `escapeHtml()`.
5. Invalid input comes back as `400` with a `fields` object, and the page shows every message next to its field at once.

## Fields and rules

| Field | Rule |
|---|---|
| Name | Required, 2–60 characters after tidying |
| Bio | Optional, up to 280 characters |
| Skills | Optional, comma-separated; max 8, each up to 24 characters; duplicates are dropped |
| GitHub | Optional; must be a full `http(s)` address on `github.com` |
| LinkedIn | Optional; must be a full `http(s)` address on `linkedin.com` |
| Website | Optional; must be a full `http(s)` address |

## Start it on your computer

1. Install Node.js 22 or newer.
2. In this folder, run `npm install`.
3. Run `npm run dev` and open http://localhost:3000.

To run the production start command: `npm start`.

## API

| Method | Address | What it does |
|---|---|---|
| GET | `/api/profiles` | The 12 newest cards |
| POST | `/api/profiles` | Makes a card. Answers 201 with the profile and its url, or 400 with `fields` |
| GET | `/p/:slug` | One card as an HTML page, or a 404 page |

Every error comes back as JSON: `{ "error": "what went wrong" }`. Validation errors also include
`"fields": { "fieldName": "message" }`.

Example request:

```http
POST /api/profiles
Content-Type: application/json

{
  "name": "Meera Iyer",
  "bio": "Second-year computer science student.",
  "skills": "JavaScript, node.js, SQL, javascript, Git",
  "links": {
    "github": "https://github.com/meera-example",
    "linkedin": "https://www.linkedin.com/in/meera-example",
    "website": ""
  }
}
```

## Deploy on Render

The repository includes a `render.yaml` blueprint:

1. Push this repository to GitHub.
2. On Render, choose **New → Blueprint** and connect this repository.
3. Apply the blueprint. Render runs `npm install` and `npm start`.

Free Render services have an ephemeral filesystem, so `data/profiles.json` can be wiped when the
service restarts or redeploys. That is expected for this task. A real database (SQLite, PostgreSQL
or MongoDB) would be the next step for permanent storage.

## How I checked it

- `npm run check` runs `check-api.mjs` against the running server (add a URL to test the live app).
  All 15 checks passed locally.
- I also tested the form by hand: submitting an empty form showed the name error next to the field,
  a bad website address was refused, a card was created, and its link opened the correct card page.
- I pasted HTML into the name and confirmed it appears as plain text on the card page.

## Project structure

```
server.js          Express app: text helpers, validation, routes and card HTML
store.js           Tiny JSON-file store
public/index.html  Form and live preview
public/app.js      Preview, fetch submit, field errors, recent cards
public/style.css   Styles for the maker and the card pages
check-api.mjs      API checker (npm run check)
requests.http      Sample requests for the VS Code REST Client
```

## What this project taught me

I learned how much of a form's real work belongs on the server: the browser preview is only a guess,
and the server has to clean, validate and escape everything again. Building the card page with
`escapeHtml()` made cross-site scripting concrete, and wiring the `400` response into per-field
messages showed me how to make validation errors useful instead of a single vague alert. Next I
would replace the JSON file with a real database so cards survive a redeploy.
