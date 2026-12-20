# BCS515B · Artificial Intelligence — static website

A single, self-contained study page for **VTU BCS515B Artificial Intelligence**
(Semester V, Scheme 2022, Credits 03, theory only — 3:0:0:0, 40 hours).

What is on it: the eight published Module 1 lectures, January 2027
exam-preparation walkthroughs for **all five** modules, the 36-question expected
set with written answers, the June/July 2026 SEE paper, the syllabus and the
textbook, the CO table with the syllabus' three e-resources, and a study-time
planner.

Same design system as the BCS503 / BCS502 / BCS501 / BCS701 / BCS714A sites —
same tokens, same components, same interactions. No build step, no framework, no
dependencies beyond Google Fonts.

This page deliberately has **no Resources & Community section and no lab
section**: BCS515B is theory-only, and the syllabus' three e-resources already
sit under Course Outcomes.

---

## Files

| File | What it is |
| --- | --- |
| `index.html` | The entire site — HTML, CSS and JS in one file (~141 KB) |
| `dr_lokesh_professor_new.png` | Profile photo used in the teacher section |
| `render.yaml` | Render Blueprint for a static deploy |
| `robots.txt` | Allows all crawlers |
| `.gitignore` | Local notes / OS files |

---

## Course facts shown on the page

| Item | Value |
| --- | --- |
| Course | Artificial Intelligence |
| Code | BCS515B |
| Semester | V · Scheme 2022 |
| Credits | 03 |
| L:T:P:S | 3:0:0:0 |
| Pedagogy | 40 hours of theory — no practical |
| CIE | 50 marks (25 internal assessment test + 25 assignment) |
| SEE | 50 marks · 3 hours · theory |
| Total | 100 marks |
| Textbook | Russell & Norvig, *Artificial Intelligence*, 3rd edition, Pearson, 2015 |
| References | Rich & Knight 3e (TMH 2013) · Luger 5e (Pearson 2011) · Nilsson (Elsevier 1980) · Saroj Kaushik (Cengage 2014) |
| e-Resources | kdnuggets "10 free must-read books on AI" · Udacity UD409 · NPTEL 106105077 |

---

## Sections

1. **Hero** — headline, four facts, featured player for M1-L1.
2. **Why this series** — three value cards.
3. **Lecture series** — course facts, featured player, topic search, watched
   progress, five module accordions, and the syllabus fact table with the
   syllabus and textbook PDFs.
4. **January 2027 SEE** — the 36-question practice PDF with its module ranges,
   plus **one in-page player per module** (all five walkthroughs play on the page;
   the M1–M5 playlist under the player switches between them).
5. **Previous paper** — the June/July 2026 SEE paper.
6. **Study time planner** — days left × hours per day → a day-by-day plan.
7. **Course outcomes** — CO1–CO5 verbatim, plus the three e-resource cards.
8. **Exam guide** — SEE/CIE assessment quoted from the syllabus, the 50-vs-100
   discrepancy callout, a 4-step routine, tips and a final-week table.
9. **Your teacher**, **FAQ**, **final CTA**.

---

## What is published, and what is not

The page shows only material that exists. Nothing is invented to fill space.

**Published**

* **Module 1 — 8 lectures**: what is AI; the state of the art; agents and
  environments; the concept of rationality; task environments and PEAS;
  properties of task environments; the structure of agents (simple and
  model-based reflex); goal, utility and learning agents.
* **January 2027 walkthroughs — all five modules** (M1 … M5), one video each,
  each with its own click-to-play player on the page (no need to leave for
  YouTube).
* **Practice PDF** — 36 questions with answers, module-wise:

  | Module | Questions |
  | --- | --- |
  | Module 1 | Q1–Q7 |
  | Module 2 | Q8–Q14 |
  | Module 3 | Q15–Q22 |
  | Module 4 | Q23–Q29 |
  | Module 5 | Q30–Q36 |

* **The June/July 2026 SEE paper**, the **syllabus PDF** and the **textbook
  PDF**, all as supplied.

**Not published — and the page says so**

* **Lectures for Modules 2–5.** No lecture videos were supplied. Each of those
  modules shows a panel saying the lecture series is not recorded yet, with a
  button to its January 2027 walkthrough. Nothing is fake-labelled as a lecture.
* **Solutions to the paper.** It was supplied without worked answers, so the
  papers section states plainly that no solutions are published.
* **Per-module hour split.** The syllabus prints only the 40-hour total, so the
  equal 8-hour split used by the planner is labelled as an assumption.
* **A CO-to-module mapping.** The syllabus prints no such table, so none is
  claimed — the module cards carry no CO chip at all.

**Flagged, not resolved**

* The syllabus prints **SEE 50 marks**; the supplied June/July 2026 paper is
  printed for **100 marks** (10 × 20, answer 5). Both are quoted on the page and
  a callout in the exam guide tells the student to confirm the scheme.

---

## Links used (all supplied, used verbatim)

**Syllabus (Google Drive PDF)**
`https://drive.google.com/file/d/1TJDowQFPHpPy8Z7H0EhUwyLkXvqvu0mB/view?usp=drive_link`

**Textbook — Russell & Norvig, 3rd edition (Google Drive PDF)**
`https://drive.google.com/file/d/1GhlFaRjxld8CfdOujrkqHnjFLxJCVwND/view?usp=drive_link`

**January 2027 — most expected questions with answers**
`https://drive.google.com/file/d/1RT-wjwwf4meBRbkBZvW3XqgovOErirYZ/view?usp=drive_link`

**Previous SEE paper**

| Paper | Link |
| --- | --- |
| June/July 2026 | `https://drive.google.com/file/d/1xxSSJWtZVfZOexBk2tDkAz0w9aqpR6VA/view?usp=drive_link` |

**Lecture videos — Module 1**

| Code | Topic | Video |
| --- | --- | --- |
| M1-L1 | What is AI? | `youtu.be/a8jNHiQgjVI` |
| M1-L2 | The State of the Art in AI | `youtu.be/hxLnlaamRRY` |
| M1-L3 | Agents and Environments | `youtu.be/PVkJXvDQVL8` |
| M1-L4 | The Concept of Rationality | `youtu.be/8xF0qLlcTIk` |
| M1-L5 | Task Environments and PEAS | `youtu.be/NPEbHW2wRhE` |
| M1-L6 | Properties of Task Environments | `youtu.be/yACyK7WKyaI` |
| M1-L7 | Structure of Agents (simple + model-based reflex) | `youtu.be/cnziq3ega6Q` |
| M1-L8 | Goal, Utility and Learning Agents | `youtu.be/oBVXWeUg_aY` |

**January 2027 walkthroughs**

| Module | Video |
| --- | --- |
| M1 Intelligent Agents & PEAS | `youtu.be/wfSf_73pGdg` |
| M2 BFS, DFS & Eight Queens | `youtu.be/wWDtVmmnjMs` |
| M3 Greedy, A* & Wumpus World | `youtu.be/xpZxlA-cW_Q` |
| M4 First-Order Logic, Quantifiers & Unification | `youtu.be/iamDGxA3WLg` |
| M5 Backward Chaining, Resolution & Planning | `youtu.be/GF601ol7yhs` |

**Syllabus e-resources**
`https://www.kdnuggets.com/2019/11/10-free-must-read-books-ai.html` ·
`https://www.udacity.com/course/knowledge-based-ai-cognitive-systems--ud409` ·
`https://nptel.ac.in/courses/106105077` (the syllabus prints the truncated
`nptel.ac.in/courses/106/105/106105077`, which 404s)

No other external hosts are referenced. The page loads nothing from the network
except Google Fonts.

---

## Editing content

All content lives in `bcs515b_data.py`; the page is generated:

```bash
python3 build_bcs515b.py     # -> bcs515b-site/index.html
python3 verify_bcs515b.py    # Playwright suite, 126 checks (serve bcs515b-site first)
```

| File | Role |
| --- | --- |
| `bcs515b_data.py` | course facts, modules, lectures, walkthroughs, papers, PDFs, COs, planner |
| `build_bcs515b.py` | writes the HTML from that data |
| `bcs515b_style.css` | the design system, shared with the other sites |
| `bcs515b_app.js` | theme, nav, accordion, search, progress, lazy players, planner, CO and e-resource tables |
| `verify_bcs515b.py` | Playwright checks (links, layout, interactions, no leftovers) |

**Publishing the Module 2 lectures** is a data edit plus a rebuild — add entries
to `MODULES[1]["lectures"]`. The "not recorded yet" panel disappears and the hero
counters update themselves.

---

## Behaviour

- **Videos load on click** — a poster facade first, the iframe only on play, via
  `youtube-nocookie.com`.
- **Watched progress** is kept in the browser tab only and resets on reload.
- **Search** filters by module title, syllabus topics, textbook chapters and
  lecture topics across all five modules.
- **Planner** budgets 1× watching, 1× notes and 1× practice per selected module.
- **Theme** toggles light/dark and remembers the choice.
- No horizontal overflow from 320 px up; verified at 320 / 390 / 768 / 1024 /
  1440 / 1920 px.

---

Prepared for **Dr. Lokesh M R**. Course facts, module topics, textbook chapters,
COs and assessment numbers are quoted from the supplied VTU BCS515B syllabus
(Annexure-II, dated 12-08-2024); question ranges come from page 1 of the author's
January 2027 practice PDF; all video titles were verified through YouTube's
oEmbed API and all Drive file names through the Drive view page.
