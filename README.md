# Pedagogika

Single-page static web app for fast searching through pedagogical test questions.

## Live site

**https://visualdoctor.github.io/pedagogika/**

## Usage

1. Open the site in any modern browser.
2. Type in the search field — results update instantly on every keystroke.
3. Click a question card to see the correct answer.
4. Press **Назад** to return to the search screen with your query preserved.

## Local development

No build step required. Serve the folder with any static file server:

```bash
# Python
python -m http.server 8080

# Node.js (npx)
npx serve .
```

Then open `http://localhost:8080` in your browser.

> **Note:** Opening `index.html` directly from the filesystem (`file://`) will not work because the app loads `test.txt` via `fetch()`. Use a local server.

## Data format (`test.txt`)

Each question block uses this structure:

```
? Question text here
+ Correct answer
- Wrong answer
- Wrong answer
```

- `?` — question text
- `+` — correct answer (shown on the answer screen)
- `-` — wrong answers (not displayed)

## Files

| File        | Description                          |
|-------------|--------------------------------------|
| `index.html`| App UI, styles, and search logic     |
| `test.txt`  | Question bank (~980 questions)       |
| `README.md` | This file                            |

## GitHub Pages

Pages is served from the `main` branch root directory. No build or configuration files are needed.
