# MHA-dle — My Hero Academia Character Guessing Game

**MHA-dle** is a browser-based, Wordle-style deduction game inspired by *My Hero Academia*. Players attempt to identify a randomly selected mystery character from a 100-character roster by analyzing attribute matches and directional clues across 9 distinct categories.

---

## Key Features

- **100-Character Roster**: Includes U.A. High School students (Class 1-A, Class 1-B, Department of Support, The Big Three), Shiketsu and Ketsubutsu students, Pro Heroes, Villains, and key supporting civilians.
- **Multilingual Autofill Search**: Supports instant filtering and keyboard navigation (`↑`, `↓`, `Enter`, `Escape`) across English real names, hero/villain aliases in parentheses, and Japanese Hiragana/Katakana readings.
- **9-Category Comparison Engine**:
  - **Exact Match (`Green`)**: Attribute matches the target character identically.
  - **Partial Overlap (`Yellow`)**: Shares key traits (e.g., multi-colored hair keywords, base quirk classifications, dual nationalities, or parent affiliations).
  - **No Match (`Red / Slate`)**: Attribute does not match the target.
  - **Directional Clues (`↑` / `↓`)**: Indicates whether the target character's **Age** is higher/lower or whether their **First Arc** occurred later/earlier in the story chronology.
- **Inline Battle Status & Sharing**: Displays an inline comic banner upon victory or surrender without blocking the guess board, complete with a one-click **Copy Result** button that generates a spoiler-free emoji grid.
- **My Hero Academia Comic Aesthetic**: Styled with U.A. Navy Blue, All Might Crimson Red, Hero Gold, Deku Emerald Green, Ben-Day halftone dot patterns, and bold manga ink borders.

---

## Project Structure

```text
academiadle/
├── index.html                           # Main single-page web application (UI, styling, and game logic)
├── my_hero_academia_characters.json     # External dataset containing 100 structured character entries
└── mha_dle_project_summary.md           # Project documentation and summary
```

---

## Character JSON Schema

Each entry in `my_hero_academia_characters.json` follows a uniform schema:

```json
{
  "name": "Izuku Midoriya (Deku)",
  "japanese_name": "みどりや いずく (デク)",
  "gender": "Male",
  "age": 16,
  "nationality": "Japanese",
  "hair_color": "Dark Green (Black with green highlights)",
  "quirk_type": "Emitter (Accumulation)",
  "occupation": "Student / Pro Hero",
  "affiliation": "U.A. High School (Class 1-A)",
  "first_arc": "Entrance Exam Arc"
}
```

---

## How to Run Locally

Because `index.html` dynamically loads `my_hero_academia_characters.json` via the browser `fetch()` API, running a lightweight local HTTP server is recommended to avoid `file://` CORS restrictions:

1. Open a terminal inside the repository folder (`C:\Users\sahai\git\academiadle`).
2. Start a local server (for example, using Python):
   ```powershell
   python -m http.server 8000
   ```
3. Open `http://localhost:8000` in your browser.

*(Note: If opened directly via `file://`, the app also includes a built-in **Load JSON File** button to select `my_hero_academia_characters.json` manually.)*