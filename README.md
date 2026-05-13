# mycorner

**my corner of the internet.** a personal site built as one clean `index.html` — no frameworks, no build steps, just html, css, and a little vanilla js.

🔗 **live site → [unusualhabibi.github.io/mycorner](https://unusualhabibi.github.io/mycorner)**

---

## what it is

a personal space that holds everything in one place:

- **about** — who i am, some facts, the vibe
- **currently** — what i'm building, reading, thinking about, and listening to right now
- **works** — links to the things i've made or where i publish
- **writing** — blog posts loaded from a json file
- **find me** — all my links across the internet
- **contact** — a direct line if you want to say something

---

## how it's built

| thing | detail |
|---|---|
| html/css/js | pure vanilla, no dependencies |
| fonts | Playfair Display · Syne · DM Mono (Google Fonts) |
| content | `blogs.json` for posts, `currently.json` for the "currently" section |
| images | local jpg/png files |
| video | background mp4 for the travel section |

---

## how to update content

**add a blog post** — open `blogs.json` and add an entry:

```json
{
  "id": 4,
  "title": "your post title",
  "category": "writing",
  "date": "may 2025",
  "readTime": "3 min",
  "excerpt": "one line that makes someone want to read it.",
  "body": "the full post text goes here."
}
```

**update "currently"** — open `currently.json` and edit any field:

```json
{
  "building": "whatever you're working on",
  "reading": "whatever book or article",
  "thinking": "whatever's on your mind",
  "listening": "whatever's on repeat"
}
```

that's it. no build step. just save and push.

---

## running locally

open `index.html` in a browser — but note that the `fetch()` calls for `blogs.json` and `currently.json` require a local server (browsers block file:// requests). the quickest way:

```bash
npx serve .
# or
python3 -m http.server
```

then open `localhost:3000` (or whatever port it gives you).

---

## deploying

this site is hosted on **github pages** from the `main` branch. any push to `main` goes live automatically.

to enable github pages on a fork or new repo: go to **settings → pages → source → deploy from branch → main / root**.

---

built by **abdullah ishaq** · 2025
