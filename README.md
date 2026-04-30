# Bench-made software

[![License: MIT](https://img.shields.io/badge/License-MIT-9C7234.svg?style=flat-square)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/Live-katadhin.github.io%2Fvanguard--floor--lead-1A1612?style=flat-square)](https://katadhin.github.io/vanguard-floor-lead/)
[![No build step](https://img.shields.io/badge/Build-None_required-5E6644?style=flat-square)](#)
[![Made with](https://img.shields.io/badge/Made_with-Plain_English-6F4E1F?style=flat-square)](#)

> A working frontline tool for a Vanguard Furniture floor lead — built with seven sentences of plain English. No code framework. No project plan. Just operator judgment, written down.

**Live demo:** [katadhin.github.io/vanguard-floor-lead](https://katadhin.github.io/vanguard-floor-lead/)

---

## What this is

A teaching artifact for a Lenoir-Rhyne University class taught onsite at Vanguard Furniture. The audience is execs and managers who run real operations and have been told for years that "real" tools require IT, Power Automate, and a six-month project.

This site is the counterargument.

It's a working triage tool for a custom upholstery floor lead. Three inputs, one recommendation, a call list. Pick what changed, how much it touches, and where in the build cycle — get back the move a senior floor lead would make, ranked by ship date impact, cost, and crew strain.

The tool itself isn't the point. The point is what's underneath: a seven-sentence prompt, written in plain English, that any operator could write for their own job.

## What's in the file

A single `index.html`. Three sections, one scroll:

1. **The tool** — five problem types × three scope levels × three build stages, each with their own recommendation, risk level, and call list. Real decision logic, not a static demo.
2. **The seven sentences** — the prompt that built the tool, formatted like an essay. The pitch lands here.
3. **Make it your own** — copy-paste template with three Vanguard-relevant fill-in examples (customer service lead, finishing supervisor, scheduling coordinator).

No build step. No dependencies beyond Google Fonts (Cormorant Garamond + Inter, loaded from CDN). No backend. No analytics. Just HTML, CSS, and ~150 lines of vanilla JavaScript.

## Why no framework

Three reasons:

- **Speed of iteration.** A single file means any operator can fork this, change the language to fit their shop, and redeploy without learning a stack.
- **Honesty about what built it.** The whole point is *plain language is enough.* Adding React would contradict the lesson.
- **Longevity.** A static HTML file will still work in fifteen years. A Next.js app probably won't.

## The lesson the tool teaches

If you can write a memo to your team, you can write a tool. The hard part isn't the code — it's the operator's mental model, written down clearly. Once that's written, an AI can use it to think the same way, and that thinking becomes the tool.

The five buttons in the demo aren't the limit. They're shortcuts. The prompt underneath handles whatever an operator describes. The buttons are the demo; the prompt is the product.

## Deploy your own copy

```bash
git clone https://github.com/Katadhin/vanguard-floor-lead.git
cd vanguard-floor-lead
# Edit index.html for your own shop's reality
git add .
git commit -m "Adapt for [your operation]"

# Push to your own GitHub
gh repo create [your-repo-name] --public --source=. --push
gh api repos/[your-username]/[your-repo-name]/pages -X POST \
  -f "source[branch]=main" -f "source[path]=/"
```

Wait 60 seconds, then visit `https://[your-username].github.io/[your-repo-name]/`.

## Adapt it for your operation

The fastest way to make this yours is to change three things in `index.html`:

1. **The decision logic** (the `decide()` function in the script tag, around line 750). This is where the recommendations live. Replace the furniture-specific scenarios with your own.
2. **The button labels** (search for `data-problem`, `data-scope`, `data-stage`). Change these to match the problems your team actually faces.
3. **The prompt block** in Section 2. Rewrite the seven sentences to describe your role, your operation, and your priorities.

Everything else — typography, colors, layout — should stay roughly as-is unless you have strong opinions. The editorial-luxury aesthetic was chosen specifically to feel like Vanguard's brand world; for other shops you may want a different visual register.

## What this is not

- Not a SaaS product
- Not a Power Automate replacement
- Not a roadmap for replacing IT
- Not a finished tool — it's an existence proof

The goal is to show that the gap between "I have a problem worth solving" and "I have a working tool" is now hours, not months. What an operator does with that gap is their call.

## License

MIT — see [LICENSE](LICENSE).

Use it, change it, fork it, ship it. The only thing asked: keep the copyright notice. Take this template, adapt it to your own shop, your own role, your own customers — that's exactly what it's for.

## Built by

**John Andrews** · Lenoir-Rhyne University · Built for Vanguard Furniture

---

*Bench-made, by someone who's done the work.*
