# Agent Instructions

## Live Preview

- This is a dependency-free static page. There is no build step, package manager, or automated test command.
- Preview `INDEX.HTML` directly in a browser or serve the workspace with a VS Code static preview/Live Server extension.
- After HTML, CSS, or JavaScript changes, reload the preview and inspect the browser console for failed resource loads or runtime errors.
- Verify the visible clock updates once per second and that the layout remains usable at both desktop and narrow viewport sizes.
- The HTML references lowercase `style.css` and `script.js`, while the files on disk are `STYLE.CSS` and `SCRIPT.JS`. Windows usually ignores this difference, but case-sensitive servers do not; keep references and filenames consistent when changing either side.

## Project Map

- `INDEX.HTML` defines the clock and loads the stylesheet and script.
- `SCRIPT.JS` reads local time and updates `#time` every second.
- `STYLE.CSS` controls the centered dark clock layout.

Keep changes focused on these three files and preserve the existing dependency-free browser setup.