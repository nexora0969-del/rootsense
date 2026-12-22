# Editing RootSense

This guide is for changing the words on the slides. You can edit in the browser, or edit the source file.

> RootSense is a Phase-I proposal. Please do not add measured results, water savings or yield claims. The project has no prototype yet.

---

## 1. Edit in the browser (easiest, no tools)

1. Open the site (https://nexora0969-del.github.io/rootsense/) in Chrome.
2. Click **Edit** in the top bar. (Or add `?edit` to the link: `.../rootsense/?edit`.)
3. Click any text on a slide and type. Titles, bullets, labels, formulas, notes and references can all be changed.
4. Your changes save by themselves in this browser. Reload the page and they are still there.

The edit bar has these buttons:

| Button | What it does |
| --- | --- |
| **Download edited version** | Saves a new `RootSense-edited.html` file with your text inside. It still works offline as one file. Send this file to anyone. |
| **Export JSON** | Saves your text changes as a small JSON file (a backup). |
| **Import JSON** | Loads a JSON backup back in. |
| **Reset to original** | Throws away your changes and restores the original text. |
| **Done** | Leaves edit mode. Your changes stay saved. |

Notes:

- Changes are stored only in **your** browser. To make them permanent for everyone, download the edited file and upload it to the website (see part 3), or edit `content.json` (part 2).
- "Reset to original" restores the text that came with the file you opened.
- If the browser blocks storage, the bar says "Session only". Your changes then last only until you close the tab, so download the edited version before closing.

---

## 2. Edit the source file

All slide text lives in **`src/content.json`**. It is one file with four sections:

| Section | What is inside |
| --- | --- |
| `slides` | The 18 slides: `title`, `lede` and `body`. The `body` holds the cards, bullets, formulas, test plan, cost table and references. |
| `parts` | The 3D part names and explanations (shown when you click a part). |
| `ui` | Small labels such as the simulation's decision words. |
| `explodedParts` | Which parts fly out in the exploded view. |

Simple rules:

- Change only the words. Keep the punctuation and the `id`, `shot`, `focus` and `kind` fields as they are.
- The text is mixed with simple HTML tags like `<p>`, `<h3>`, `<strong>` and `<em>`. Change the words between the tags, not the tags.
- If a tag opens (`<p>`), its closing tag (`</p>`) must stay.
- Do not change numbers that describe the project. They come from the Phase-I proposal.
- `{{icon:drop}}` and similar tokens draw small icons. Leave them alone.

Then rebuild:

```bash
npm install     # only the first time
npm run build   # writes dist/index.html (one offline file)
npm test        # optional: checks the control logic
```

Open `dist/index.html` in Chrome to see the result.

---

## 3. Put the new version on GitHub Pages

The public site is the `index.html` file in the `rootsense` repository on GitHub.

### With the GitHub website (no terminal)

1. Go to https://github.com/nexora0969-del/rootsense and sign in.
2. Click `index.html`, then the pencil (Edit) icon.
3. Replace the whole content with your new `dist/index.html` file (open it in a text editor, select all, copy).
4. Click **Commit changes**. Wait about one minute, then reload https://nexora0969-del.github.io/rootsense/.
   (If you still see the old version, wait a few minutes: GitHub keeps pages cached for up to 10 minutes.)

### With a terminal (if the deploy folder is on your computer)

```bash
cp dist/index.html /path/to/rootsense-pages/index.html
cd /path/to/rootsense-pages
git add index.html
git commit -m "Update RootSense presentation"
git push
```

---

## 4. Quick checklist

- [ ] No new numbers or results were added (Phase-I only).
- [ ] The page opens and the 3D farm still moves.
- [ ] Slide 14 (the simulation) still works.
- [ ] The phone layout still looks right (open it on a phone or a narrow window).
- [ ] You tested the downloaded edited file before sending it.
