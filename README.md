# slides_foundations

This project is a Reveal.js-based presentation. It uses Reveal.js as a git submodule and renders slides from `slides.md`.

## Setup

1. **Clone the repository:**
   ```bash
   git clone <your-repo-url>
   cd slides_foundations
   ```
2. **Initialize the reveal.js submodule:**
   ```bash
   git submodule update --init --recursive
   ```
3. **Serve the slides locally:**
   You can use any static file server. For example, with Python 3:
   ```bash
   python3 -m http.server
   # Then open http://localhost:8000 in your browser
   ```

## Editing Slides

- Edit `slides.md` to change the content.
- The main `index.html` loads slides from `slides.md` using Reveal.js's Markdown plugin.

## Adding/Updating reveal.js

- To update reveal.js, run:
  ```bash
  git submodule update --remote
  ```
