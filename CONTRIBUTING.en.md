# Contributing the committee's dreaded questions 🎓

[繁體中文](CONTRIBUTING.md) · **English**

Add a classic question you (or a friend) got in a thesis defense.

**Every contribution goes through a pull request** — nobody pushes to `main` directly. A ⭐ from the header is always welcome too!

The content lives in standalone data files, so **you never touch `index.html`**:

| File | Contents |
| --- | --- |
| `quotes.js` | Committee questions + survival tips |
| `reasons.js` | Defense survival rules |

<br>

## How to add a question

1. Click **Fork** in the top-right.
2. Open **`quotes.js`** and append an entry to `window.QUOTES`:
   ```js
   { en: "So… what is the actual contribution of your thesis?", zh: "The classic opener. Nail your one-sentence contribution." },
   ```
   - `en`: the committee's question (shown as big text; English or Chinese).
   - `zh`: a survival tip or bit of commentary.
3. Commit → open a **pull request** describing what you added.

To add a survival rule, edit **`reasons.js`**:
```js
{ title: "Rule", zh: "Explanation (Chinese)" },
```

<br>

## A few ground rules

- Keep it funny and useful — **don't punch down** at real people, and don't name specific committee members or schools.
- One to a few questions per PR, so it's easy to review.
- One English line plus one Chinese line, to keep the site bilingual.
- Not sure whether to add something? Open an issue to discuss first.

<br>

## Code changes

Interface, animation, sharing, and theme changes are welcome too — open a PR with a short description.

Thanks for making the next person's defense a little less scary. May we all graduate. 🎓
