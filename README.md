# Bash Scripting Challenge

An interactive, browser-based quiz to practice bash scripting — from basics
to the kind of scripting you'll actually use in a DevOps role (log
searching, process management, health checks, log rotation, disk alerts).

No install, no server, no dependencies. It's a single HTML file that runs
entirely in your browser.

## Who this is for

Anyone moving from a general scripting/support background toward
DevOps-style work, or just wanting to sharpen bash fundamentals before
interviews.

## How to run it

**Option 1 — clone and open**

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
open index.html      # macOS
# or
xdg-open index.html  # Linux
# or just double-click index.html in your file explorer
```

**Option 2 — download just the file**

Download `index.html` from this repo and open it directly in any modern
browser (Chrome, Firefox, Edge, Safari). That's it.

## What's inside

The challenge has 8 levels, 30 questions total:

| Level | Focus | Format |
|---|---|---|
| 1 | Basics (`ls`, `pwd`, `mkdir`, `tail`) | One-line command |
| 2 | Variables and control flow (`if`, `for`, command substitution) | One-line command |
| 3 | DevOps essentials (`find`, `grep -r`, `kill`, `set -e`) | One-line command |
| 4 | Full scripts (health check, log rotation, disk-space alert) | Multi-line script, checked against key requirements rather than an exact match |
| 5 | Functions and arguments (`$1`, `$#`, `$@`, `return`) | One-line command |
| 6 | Text processing (`awk`, `sed`, `cut`, `grep -c`, `sort`/`uniq`) | One-line command |
| 7 | Arrays and loops (declaring, expanding, `while`, appending) | One-line command |
| 8 | Error handling and traps (`set -u`, `set -o pipefail`, `trap`, `$?`) | One-line command |

For one-liners, your answer is checked against a small set of accepted
correct forms. For full scripts, your answer is checked against a checklist
of required elements (e.g. "uses `curl`", "exits with status 1 on
failure") since there's more than one valid way to write a script — you'll
see exactly which requirements passed or failed.

Each question has a hint button if you get stuck, and a skip button to move
on.

## Customizing or extending

All questions live in the `levels` array near the top of the `<script>`
tag in `index.html`. To add a question:

- **One-liner:** add an object with `q` (the question), `a` (an array of
  acceptable answers), and `hint`.
- **Full script:** add an object with `q`, `hint`, and `checks` — an array
  of `{ re: /regex/, label: "description" }` pairs. A script passes when
  it matches every regex in the list.

No build step — just edit and reload the page.

## Contributing

Feel free to fork this and add your own levels (Docker, AWS CLI, Ansible,
etc.) or open a PR with more questions.
