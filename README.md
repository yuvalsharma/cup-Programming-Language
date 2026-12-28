# Cup Programming Language (v1.0.0)

**Cup** is a beginner-friendly programming language designed with clean, readable syntax (`fill`, `pour`, `sip`, `when`, `orwhen`, `brew`, `serve`, `try`, `spill`).

> **Note:** This repository distributes the official Windows setup installer and documentation only. Cup's source code is not publicly included.

---

## Features

- Simple, readable keywords with optional semicolons (newlines end statements)
- Interactive REPL (`cup`) and direct script runner (`cup run`)
- Built-in syntax checker (`cup check`)
- Safe error handling with `try` / `spill`
- Functions (`brew` / `serve`), loops (`repeat`, `while`, `each`), and custom structures (`mold`)
- Per-user Windows installer with no admin rights required

---

## Installation (Windows)

1. Open the **Releases** section on the right side of this page and download **`CupSetup-1.0.0.exe`**.
2. Run the installer.
   - If Windows SmartScreen displays **"Windows protected your PC"**, click **More info → Run anyway** (normal for self-published installers).
3. Keep **Add Cup to PATH** checked so `cup` works from any folder and terminal.
4. Click **Finish**, then open a **new** PowerShell window (or completely close and reopen VS Code) and verify:

```powershell
cup version
```

Expected output:

```text
cup v1.0.0
```

---

## Quick Example

Save the code below as `hello.cup`:

```cup
fill name = sip("Your name: ")
fill marks = to_num(sip("Enter marks: "))

pour "Hello, {name}!"

when marks >= 85 {
    pour "Grade: Distinction"
} orwhen marks >= 50 {
    pour "Grade: Pass"
} else {
    pour "Grade: Try Again"
}
```

Run it from any terminal (including the VS Code terminal):

```powershell
cup run hello.cup
```

---

## Terminal Commands

| Command | What it does |
| :--- | :--- |
| `cup` | Opens the interactive `cup>` REPL |
| `cup run file.cup` | Runs a `.cup` program |
| `cup file.cup` | Shorthand to run a `.cup` program |
| `cup check file.cup` | Checks syntax without running the file |
| `cup version` | Prints the installed Cup version |

---

## Documentation

Read **[cup_complete_book.pdf](cup_complete_book.pdf)** for step-by-step instructions on installing Cup, setting up VS Code, every terminal and REPL command, and the full language syntax with examples.

---

## License

Copyright © 2026 **Yuval Sharma**. All rights reserved.

Distributed as freeware under the terms in **[LICENSE](LICENSE)**. Cup itself and its documentation are free to use personally, educationally, or commercially, and any `.cup` programs you write belong entirely to you. Redistribution, modification, or selling of the Cup installer, binary, or book is not permitted without written permission.

Author: [Yuval Sharma](https://github.com/yuvalsharma)
