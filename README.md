# BCS502 · Computer Networks — static website

A single, self-contained study page for **VTU BCS502 Computer Networks**
(Semester V, Scheme 2022, Credits 04, IPCC — 40 theory hours + 8–10 lab slots).

What is on it: the three published Module 1 lectures, January 2027
exam-preparation walkthroughs for Modules 1–4, the 36-question expected set with
written answers, both recent SEE papers, the ten IPCC lab experiments, the
syllabus and textbook, the CO table with the syllabus' three NPTEL resources, and
a study-time planner.

Same design system as the BCS503 / BCS501 / BCS701 / BCS714A sites — same tokens,
same components, same interactions. No build step, no framework, no dependencies
beyond Google Fonts.

---

## Files

| File | What it is |
| --- | --- |
| `index.html` | The entire site — HTML, CSS and JS in one file (~146 KB) |
| `dr_lokesh_professor_new.png` | Profile photo used in the teacher section |
| `render.yaml` | Render Blueprint for a static deploy |
| `robots.txt` | Allows all crawlers |
| `.gitignore` | Local notes / OS files |

---

## Course facts shown on the page

| Item | Value |
| --- | --- |
| Course | Computer Networks |
| Code | BCS502 |
| Semester | V · Scheme 2022 |
| Credits | 04 |
| L:T:P:S | 3:0:2:0 |
| Pedagogy | 40 hours of theory + 8–10 lab slots |
| CIE | 50 marks (IPCC: 25 theory + 25 practical) |
| SEE | 50 marks · 3 hours · theory (practical has CIE only) |
| Total | 100 marks |
| Textbook | Forouzan, *Data Communications and Networking*, 5th edition, Tata McGraw-Hill, 2013 |
| References | Peterson & Davie, *Computer Networks: A Systems Approach*, 4e · Mir, *Computer and Communication Networks*, 2e · Stallings, *Data and Computer Communication*, 10e |
| e-Resources | the three NPTEL links the syllabus prints (`106105183/L01`, `106105081/L25`, `10610…`) |

---

## Sections

1. **Hero** — headline, four facts, featured player for M1-L1.
2. **Why this series** — three value cards.
3. **Lecture series** — course facts, featured player, topic search, watched
   progress, five module accordions, and the syllabus fact table with the
   syllabus PDF.
4. **January 2027 SEE** — the 36-question practice PDF with its module ranges,
   plus a walkthrough card for each module.
5. **Previous papers** — the June/July 2026 and June/July 2025 SEE papers.
6. **Lab** — the ten IPCC experiments, verbatim, with the NS2/NS3 note.
7. **Study time planner** — days left × hours per day → a day-by-day plan.
8. **Course outcomes** — CO1–CO4 verbatim, plus the three NPTEL cards.
9. **Exam guide** — the SEE and IPCC assessment quoted from the syllabus, a
   4-step routine, tips, and a final-week table.
10. **Your teacher**, **Resources**, **FAQ**, **final CTA**.

---

## What is published, and what is not

This page deliberately shows only material that exists. Nothing is invented to
fill space.

**Published**

* **Module 1 — 3 lectures**: data communications and network types; switching
  and the internet; protocol layering.
* **January 2027 walkthroughs — Modules 1, 2, 3 and 4**, one video each.
* **Practice PDF** — 36 questions with answers, module-wise:

  | Module | Questions |
  | --- | --- |
  | Module 1 | Q1–Q7 |
  | Module 2 | Q8–Q16 |
  | Module 3 | Q17–Q24 |
  | Module 4 | Q25–Q30 |
  | Module 5 | Q31–Q36 |

* **Both previous papers** (June/July 2026, June/July 2025).
* **The textbook PDF** and the **syllabus PDF**, both as supplied.

**Not published — and the page says so**

* **Lectures for Modules 2–5.** No lecture videos were supplied. Each of those
  modules shows a panel saying the lecture series is not recorded yet, with a
  button to its January 2027 walkthrough. Nothing is fake-labelled as a lecture.
* **Module 5 walkthrough.** The link supplied for it
  (`youtu.be/ikrOEqn8c7I`) is **not public** — YouTube's oEmbed API returns
  `403 Forbidden` and the watch page has no title. It is therefore *not* on the
  page; the Module 5 slot says "Coming soon" and points students at the
  practice set instead. Send a public link and it is a one-line data edit.
* **Solutions to the two papers.** The papers were supplied without worked
  answers, so the papers section states plainly that no solutions are published.
* **Per-module hour split.** The syllabus prints only the 40-hour total, so the
  equal 8-hour split used by the planner is labelled as an assumption on the page.

---

## Links used (all supplied, used verbatim)

**Syllabus (Google Drive PDF)**
`https://drive.google.com/file/d/13UzAn_w8Nm5Zh_9A9Nz0XQ2dSQEif2BR/view?usp=drive_link`

**Textbook — Forouzan, 5th edition (Google Drive PDF)**
`https://drive.google.com/file/d/1B1pixzRDgidqr-4wmdWqecUKLq5Hi-oT/view?usp=drive_link`

**January 2027 — most expected questions with answers**
`https://drive.google.com/file/d/1lnGknZTb-xhQlx1KCpfoo4Y3PM7QdKhV/view?usp=drive_link`

**Previous SEE papers**

| Paper | Link |
| --- | --- |
| June/July 2026 | `https://drive.google.com/file/d/1V_N06aPDVFdiLk8-xgvh_OXLTQ_3k-Qi/view?usp=drive_link` |
| June/July 2025 | `https://drive.google.com/file/d/1nDUQDY30ckVZB3S90IXOAQmvEdthUGiB/view?usp=drive_link` |

**Lecture videos — Module 1**

| Code | Topic | Video |
| --- | --- | --- |
| M1-L1 | Data Communications and Network Types | `youtu.be/PCZHhUs2jZs` |
| M1-L2 | Switching and Internet Overview | `youtu.be/BNXQbAF4HWM` |
| M1-L3 | Protocol Layering | `youtu.be/r5onylJ3XFk` |

**January 2027 walkthroughs**

| Module | Video |
| --- | --- |
| M1 Data Communication, Network Layers & Switching | `youtu.be/34P61DbGQvI` |
| M2 Error Detection, Data Link & MAC | `youtu.be/sGqL_pV-iKc` |
| M3 Network Layer, IP Addressing & Routing | `youtu.be/AY61Zkb_MGw` |
| M4 Transport Layer, TCP & UDP | `youtu.be/XHanbWJRK70` |
| M5 — | *supplied link is private; not published* |

**Syllabus e-resources (NPTEL)**
`https://www.digimat.in/nptel/courses/video/106105183/L01.html` ·
`http://www.digimat.in/nptel/courses/video/106105081/L25.html` ·
`https://nptel.ac.in/courses/10610`

**Community** — YouTube `@Dr.LokeshMR`, LinkedIn `lokesh-m-r-b6880b169`,
Instagram `lokeshmrmysore`, Telegram `-1003930242341`, WhatsApp
`0029VbE13OS7dmeY7Rsgf12o`, GitHub `lokeshmr23`.

No other external hosts are referenced. The page loads nothing from the network
except Google Fonts.

---

## Editing content

All content lives in `bcs502_data.py`; the page is generated:

```bash
python3 build_bcs502.py     # -> bcs502-site/index.html
python3 verify_bcs502.py    # Playwright suite, 80 checks (serve bcs502-site first)
```

| File | Role |
| --- | --- |
| `bcs502_data.py` | course facts, modules, lectures, walkthroughs, lab, papers, PDFs, COs, planner |
| `build_bcs502.py` | writes the HTML from that data |
| `bcs502_style.css` | the design system, shared with the other sites |
| `bcs502_app.js` | theme, nav, accordion, search, progress, lazy players, planner, CO and lab tables |
| `verify_bcs502.py` | Playwright checks (links, layout, interactions, no leftovers) |

**Publishing the Module 5 walkthrough or the Module 2 lectures** is a data edit
plus a rebuild — add `"M5": ("Title", "<video id>")` to `JAN2027["videos"]`, or
entries to `MODULES[1]["lectures"]`. The "not published" panels disappear and the
hero counters update themselves.

---

## Behaviour

- **Videos load on click** — a poster facade first, the iframe only on play, via
  `youtube-nocookie.com`.
- **Watched progress** is kept in the browser tab only and resets on reload.
- **Search** filters lecture topics across all five modules.
- **Planner** budgets 1× watching, 1× notes and 1× practice per selected module.
- **Theme** toggles light/dark and remembers the choice.
- No horizontal overflow from 320 px up; verified at 320 / 390 / 768 / 1024 /
  1440 / 1920 px.

---

Prepared for **Dr. Lokesh M R**. Course facts, module topics, textbook chapters,
COs, lab experiments and assessment numbers are quoted from the supplied VTU
BCS502 syllabus (Annexure-III, dated 12-08-2024); question ranges come from page
1 of the author's January 2027 practice PDF; all video titles were verified
through YouTube's oEmbed API and all Drive file names through the Drive view page.
