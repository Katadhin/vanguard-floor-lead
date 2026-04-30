# A tool from the floor, not the IT queue

A working frontline triage tool for a Vanguard Furniture floor lead — built with a seven-sentence prompt, no code framework, no IT ticket.

Made for the Lenoir-Rhyne University class taught onsite at Vanguard, demonstrating how managers and execs can build their own AI tools without Power Automate or a developer.

## What's here

A single HTML file. Three sections, one scroll:

1. **The tool** — a live floor-lead triage console for the upholstery shop. Pick what changed, how much it touches, and where in the build cycle. The recommendation, risk level, and call list update live.
2. **The prompt** — the seven sentences that built the tool, in plain English. The pitch lands here.
3. **The template** — copy-paste prompt structure attendees can adapt to their own role on Monday.

## To deploy on GitHub Pages

```bash
cd ~/Documents/GitHub
mkdir vanguard-floor-lead && cd vanguard-floor-lead
git init
git add index.html README.md
git commit -m "Initial site"
gh repo create vanguard-floor-lead --public --source=. --push
gh repo edit --enable-pages --pages-branch main
```

Then visit `https://[your-username].github.io/vanguard-floor-lead`.

If `gh repo edit --enable-pages` doesn't work on your CLI version, enable Pages from the repo settings page in the browser — Settings → Pages → Source: main branch, root.

## What it's *not*

Not a SaaS product. Not a Power Automate replacement. Not a roadmap.

It's an existence proof. A demo that the tool a frontline operator wants on Monday morning can be built by that operator, in plain English, in an afternoon.

## Built by

John Andrews · Lenoir-Rhyne University · Built for Vanguard Furniture
