# Who's Making That Noise? – Moth Day sound quiz

A sound quiz for a school "Moth Day" stall. Students hear 15 mystery sounds: 8 made by insects and 7 by look-alike animals, machines and objects. For each sound they pick from four answers, one of which is always "An insect". Checking the answer shows a photo of what really made the sound with a short fact. A results screen at the end sums up why insects make sounds.

## Running it

The quiz is plain HTML, CSS and JavaScript with no build step and no dependencies.

- **Simplest:** open `index.html` in a browser. Some browsers block audio from `file://` pages; if the sounds don't play, use the next option.
- **Local server:** from this folder run `python3 -m http.server 8000`, then open <http://localhost:8000>.
- **Online:** any static host works (GitHub Pages, Netlify and so on). Check the licences in `CREDITS.md` before publishing it publicly.

The page loads its fonts from Google Fonts; without internet it falls back to system fonts and still works.

## Controls

| Key | Action |
|---|---|
| Space | Play or stop the sound (it repeats until stopped) |
| ← → | Previous or next sound |
| 1–4 | Pick answer A–D |
| A | Check or hide the answer |
| R | Jump to the results |

"Change sounds" (top right) lets you swap any clip for your own file during a session; replacements are saved in that browser only.

## Files

```
index.html     the whole quiz: layout, styles, question data and logic
sounds/        15 MP3 clips (trimmed to 4–11 s, volume-matched)
img/           15 JPG photos shown when the answer is revealed
CREDITS.md     source and licence of every sound and photo
```

## Editing questions

All questions live in the `S` array near the top of the `<script>` in `index.html`. Each entry has:

- `ins`: `1` if the right answer is an insect, `0` if not
- `o`: the three answers other than "An insect"
- `ans`: the right answer (must match one option exactly)
- `name`, `fact`, `why`: shown when the answer is revealed and on the results screen
- `fx` (optional): all four options in a fixed order, used where you want exact positions; an empty string `''` shows a blank, unselectable option

Below the array:

- `ORDER` sets the order questions are shown in (by their position in `S`).
- `p` on an entry (or `P0` for the older entries) sets where "An insect" is inserted in its options (0 = A … 3 = D).
- `F0` and `I0` list the sound and photo file for each entry in `S`.
