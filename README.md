
# WYSIWYG Blog Editor (Next.js + Tiptap)

A complete rich-text blog editor implementing all features requested:
- **Text formatting**: bold, italic, underline, strikethrough
- **Headings**: H1, H2, H3
- **Lists**: bullet and ordered
- **Blockquotes**
- **Code blocks**
- **Image embedding**
- **Hyperlinks**
- **Text alignment**: left, center, right
- **Title & Tags** inputs
- **Preview mode**
- **Save Draft / Publish** buttons

> Storage is local-only for this demo (LocalStorage). Publishing moves the draft into a local "published" list.

## Getting Started

```bash
# 1) Install deps
npm install

# 2) Run dev server
npm run dev

# 3) Open
http://localhost:3000
```

## Tech

- Next.js (App Router, TypeScript)
- [Tiptap](https://tiptap.dev/) editor + StarterKit
- Minimal CSS (no Tailwind required).

## Notes

- Image embedding uses a URL prompt (paste any public image URL).
- Links use a prompt too. Clear link by submitting an empty value.
- This demo avoids a backend; to persist to a database, replace `lib/storage.ts` with API calls.
- Vercel deploy works, but remember LocalStorage is per-browser. A real app should use a database.
