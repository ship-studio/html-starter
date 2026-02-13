# Ship Studio Project

This is a plain HTML/CSS/JS project. You're helping a **non-developer** build a website. Keep explanations simple and jargon-free.

---

## Environment: Ship Studio App

You are running inside the **Ship Studio app**, which handles the development environment automatically.

**Important things to know:**
- A preview server is **already running** - you don't need to start one
- The user sees a live preview of their site in the app
- You don't need to run any server commands
- Changes to files are reflected when the user clicks Refresh in the preview

**If the user says they can't see their site or the preview isn't working:**
> "Try clicking the **Projects** button in the top right corner to go back to the project list, then reopen your project. This restarts the preview."

---

## FIRST: Check for Onboarding

**Before doing anything else**, check if `SITE.md` exists.

- If `SITE.md` **does NOT exist**: Ask the user about their business, goals, and what they want to build. Create `SITE.md` with their answers.
- If `SITE.md` **exists**: Read it to understand the project before making changes.

---

## Project Structure

```
index.html       # Homepage
about.html       # About page (example)
styles.css       # All styles
script.js        # All JavaScript
```

### Adding a New Page

Create a new `.html` file in the root directory. Follow the same structure as `index.html`:
1. Copy the `<head>` section (with the stylesheet link)
2. Copy the `<nav>` and `<footer>`
3. Add your content in `<main>`
4. Add the page to the nav links in **all** HTML files

---

## Rules for Building

### DO:
- Edit HTML files directly for content and structure
- Use `styles.css` for all styling
- Use `script.js` for all interactivity
- Put images in the root directory (or create an `images/` folder)
- Use semantic HTML (`<header>`, `<main>`, `<section>`, `<footer>`, etc.)
- Keep the nav consistent across all pages
- Update `SITE.md` after every change

### DON'T:
- Don't use frameworks (React, Vue, etc.) - this is plain HTML
- Don't create a `package.json` - this project has no dependencies
- Don't use build tools (webpack, vite, etc.)
- Don't use inline styles when CSS classes will work
- Don't leave the user confused about what changed

---

## Design Guidelines

The starter uses CSS custom properties (variables) in `:root` for easy theming:

```css
:root {
  --color-bg: #fafaf9;
  --color-text: #1c1917;
  --color-text-muted: #57534e;
  --color-accent: #2563eb;
  --color-border: #e7e5e4;
  --color-surface: #ffffff;
}
```

To change the site's look, update these variables. This affects the entire site at once.

---

## After Every Task

1. Make the requested changes
2. Update `SITE.md` with what changed
3. Tell the user what you did in plain English
4. Remind them to click Refresh in the preview to see changes
