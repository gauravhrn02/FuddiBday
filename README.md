# 🎂 Kirti's Birthday Surprise — Guide

One file does everything: **`index.html`**. Open it in any browser to preview. Open it in Notepad (or any text editor) to edit.

## 1. Edit the content (easy part)

Open `index.html`, find the block near the top marked **`⭐ CONFIG — EDIT THIS PART ONLY ⭐`**. Change only what's inside:

- `name` — the birthday person ("Kirti")
- `sender` — who it's from ("Gaurav")
- `dateText` — shown at the end ("4th August")
- `photos` — see below
- `gallery` — up to a few small photos on the final screen
- `wishTitle`, `wish`, `signOff` — write the actual message here (blank lines = new paragraphs)
- `musicUrl` — optional background song link (leave `""` for none)

Don't touch anything below the line that says *"You can stop editing here."*

## 2. Add photos

Two ways, per screen (`landing`, `guess`, `confirm`, `final`):

- **Easiest:** put your image files (e.g. `kirti.jpg`) in the **same folder** as `index.html`, then write the file name: `landing: "kirti.jpg"`.
- Or paste a web image link: `landing: "https://..."`.
- Leave `""` and it shows a cute emoji placeholder — so it always looks fine even before you add photos.

## 3. The flow (what she'll see)

Wish from Gaurav → guess what it's for (wrong answers → *"itne galat kaise ho sakte ho"* meme, loops back) → "Birthday? Sure?" → "Read the wish?" → "Really?" → "Sure??" → "For real??" → drum-roll build-up → **the wish + confetti**. The teasing "No" buttons dodge your finger, so nothing ever blocks her — she can always move forward.

Built mobile-first: works great opened on a phone.

## 4. Host it free on GitHub Pages

1. Create a free account at github.com.
2. Click **New repository** → name it e.g. `kirti-birthday` → **Public** → Create.
3. On the repo page: **Add file → Upload files** → drag in `index.html` (and any photo files) → **Commit changes**.
4. Go to **Settings → Pages** → under *Branch* pick **main** and **/ (root)** → **Save**.
5. Wait ~1 minute, refresh. Your live link appears at the top:
   `https://<your-username>.github.io/kirti-birthday/`
6. Share that link with Kirti on 4th August. 🎉

**Tip:** test the link on your own phone first to make sure photos load.

### Alternative (no account, instant): Netlify Drop
Go to **app.netlify.com/drop** and drag the whole folder in — you get a link immediately. Great for a quick test.
