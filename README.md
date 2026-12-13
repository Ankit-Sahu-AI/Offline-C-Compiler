# Offline Browser C Compiler

## Overview

Offline Browser C Compiler is a lightweight, self-contained single-file HTML application that lets you write, edit, and execute C programs directly in your web browser without an internet connection or external server.

## Key Features

- **100% Offline Execution**: Powered by an embedded JSCPP runtime bundled directly inside the HTML file.
- **Syntax Highlighting & Line Numbers**: Custom dark-themed code editor with live C syntax highlighting and synchronized line-number gutter.
- **Error Line Highlighting**: Visually highlights lines with syntax or runtime errors in both the editor and gutter.
- **Standard Input Support**: Dedicated input field for supplying space- or newline-separated values to `scanf`.
- **Quality-of-Life Controls**: Adjustable font size (`A-` / `A+`), quick clear button, auto-save support, and `Ctrl+Enter` shortcut to run code.
- **Responsive Dark UI**: Clean, mobile-friendly dark interface styled with CSS variables.

## Tech Stack

- **HTML5 & CSS3**: Single-file layout, responsive styling, and custom editor overlay.
- **Vanilla JavaScript**: Editor synchronization, auto-save, and execution wiring.
- **JSCPP (Bundled)**: In-browser C/C++ interpreter for offline code execution.

## How to Run

1. Download `offline_c_compiler.html`.
2. Double-click the file to open it in any modern web browser (Chrome, Firefox, Edge, Safari).
3. Write your C code in the `main.c` editor, provide optional `scanf` inputs in the Input box, and click **▶ Run** (or press `Ctrl+Enter`).