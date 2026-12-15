# Files to TXT Merger

A single-page tool that merges many source files, or a whole project folder, into one text block, ready to paste into an AI chat as context.

**Live:** https://deocomate.github.io/convert-multiple-files-to-txt/

## Features

- **Add files your way:** drag and drop files or folders, paste them from File Explorer (Ctrl+V), or pick files or a whole folder.
- **Smart skipping:** respects the project's `.gitignore` and always skips noise such as `.git/`, `node_modules/`, `vendor/`, `build/` and `dist/`.
- **Shows what was skipped**, so you know exactly what went into the output.
- **One-click copy** of the merged text, with each file's path as a header.

## Tech

One `index.html`: vanilla JavaScript, the File System Access API and Tailwind CSS. Everything runs in the browser; no file leaves your machine.
