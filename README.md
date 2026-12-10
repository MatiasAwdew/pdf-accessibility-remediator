# Document Accessibility Remediator

A tool we built that makes PDFs, Word documents and PowerPoint files accessible (Section 508, WCAG 2.1/2.2 AA,
PDF/UA-1). It fixes the repetitive problems automatically, writes alt text and table descriptions
with AI, and leaves only the judgment calls for a person to review.

**Try it free at [docremediator.com](https://docremediator.com)** (no sign-up; files are deleted
after one day).

**At a glance:** tested on 379 public PDFs (3,919 pages from 138 organizations): 2% passed every
automated check before, 55% after, and 94% once alt text is added · 97% fewer PDF/UA failures ·
0 files made worse · 7 seconds median per file · every AI decision approved by a person ·
300+ automated tests

*The source code is private. This page shows what the tool does and the results. We're happy to walk
through the code or give a live demo: reach Matias on [LinkedIn](https://www.linkedin.com/in/matiasawdew).*

## Demo

https://github.com/user-attachments/assets/ae6c6dd0-5ba3-4505-9481-144f5c6e0f65

**46-second demo:** a 9-page report auto-tagged by Acrobat goes in with 55
failing checks and comes out passing PAC 2026 and the Acrobat Accessibility Checker.

![PAC 2026 before and after. Before: not PDF/UA compliant, with failures in Content, Structure Elements, Alternative Descriptions and Metadata. After: the PDF/UA requirements checked by PAC are fulfilled, every checkpoint passes.](images/pac-before-after.png)

![The tool's review screen: 9 problems fixed automatically, 12 AI suggestions for a person to review, 0 needing manual work, failing checks 55 before and 2 after (the last 2 clear once the reviewer approves). Below, a bar chart with the alt text Claude wrote for it.](images/review-screen.png)

## What it does

**PDFs**
- Tags untagged PDFs (with OCR for scanned pages) and repairs existing tag trees: headings,
  lists, tables (header cells, scope, summaries), links, reading order, artifacts
- Rebuilds complex tables with multi-row headers (column and row spans, header-to-cell links)
- Fixes fillable forms: field descriptions for screen readers, tab order, embedded fonts
- Writes figure alt text, document titles and table summaries with AI, and holds charts and
  diagrams for a person to check (visitors can also connect their own Claude, ChatGPT or Gemini key)
- Fixes fonts, metadata, language, contrast, bookmarks and tab order
- Validates every file with veraPDF (PDF/UA-1) and reports exactly what is left
- **Tag editor:** a person can fix the tag tree, reading order and tables directly in the browser
- **Evidence report:** a downloadable Report PDF compares the original and the fixed file rule by
  rule, labels each remaining issue with its WCAG 2.1 AA criterion, and marks which ones affect
  screen reader users

**PowerPoint (.pptx)**
- Fixes slide titles, reading order, alt text, table headers, link text and the document title and
  language, and checks the result against PowerPoint's Accessibility Checker rules

**Word documents (.docx)**
- Turns bold "fake" headings into real heading styles, typed bullets into real lists, and
  tab-aligned text into tables
- Sets table header rows (repeating on each page), removes blank rows, splits tables that use
  merged rows as section titles
- Writes alt text for pictures and charts, fixes vague link text, low contrast and empty spacing lines,
  moves text boxes into reading order, and sets the title and language
- Checks the result against both **Word's Accessibility Checker** rules and the **HHS Section 508
  Word checklist**, and can run Word's own checker to confirm

**Built for review, not blind automation.** Every judgment call (alt text, heading levels, link
wording, table descriptions) appears in a review screen where a person can accept, edit or reject it
before downloading the final file.

## Results

| Test | Result |
|---|---|
| **379 public PDFs** (3,919 pages from 138 government, education, health and nonprofit websites; none used during development) | Pass every automated check: 2% before, **55% after**, 94% once alt text is added. PDF/UA failures 575,488 -> 19,662 (97% fewer). 0 files made worse, 0 failed to process, 7 s median per file |
| Random 30 of the passing files, checked by hand | 0 PDF/UA failures in PAC 2026, 0 failed rules in Acrobat's Full Check, read with NVDA |
| **35 real public documents** (396 pages: agendas, county reports, IRS forms) | Automated accessibility failures cut by 91% (1,386 -> 123), typically about a minute per document, 0 crashes, no lost content |
| Demo report (9 pages, auto-tagged by Acrobat) | 55 failing checks before; passes PAC 2026 and the Acrobat Accessibility Checker after review |
| Sample report, Word version | Fails 9 checks before; passes Word's checker rules + HHS 508 after |
| Sample report, untagged PDF | Fails 11 PDF/UA checks before; passes veraPDF PDF/UA-1 after |
| Unusual Word files (Apache POI test suite: forms, charts, nested tables, old Word formats) | 0 crashes; anything that needs a person is flagged with the reason |
| Synthetic stress test (untagged, scanned, complex tables, forms, broken files) | Failing checks cut by 91% (89 -> 8); broken files refused with a clear reason, 0 crashes |
| Real documents we remediated with it | Pass the Acrobat Accessibility Checker and PAC 2026 |
| **200 more public PDFs** (half of them the kind of federal, state, university and health documents remediation vendors handle) | 98% pass every automated check or need only alt text |
| Screen reader checks | Fixed files read with NVDA and JAWS in Acrobat |
| Automated tests | 530+ |

## Try it yourself

[`samples/`](samples) has before and after files you can open in Acrobat, PAC, or Word
(Review > Check Accessibility):

- **Demo report** (the one in the video): [before](samples/lakeview-annual-report-2025.pdf) (9 pages,
  auto-tagged by Acrobat) and [after](samples/lakeview-annual-report-2025-a11y.pdf)
- **Sample report**, as a Word file ([before](samples/sample-annual-report.docx),
  [after](samples/sample-annual-report-a11y.docx)) and as an untagged PDF
  ([before](samples/sample-annual-report.pdf), [after](samples/sample-annual-report-a11y.pdf))

![Before and after: the sample report fails 9 Word checks and 11 PDF/UA checks before, and passes all of them after](images/before-after.png)

## How results are checked

Every file goes through four layers, and the report keeps them apart:

1. **The tool's own checks**: structure that can be decided mechanically (alt text present,
   heading order, table headers, tagged links and form fields, consistent tag tree)
2. **An independent validator**: veraPDF for PDF/UA-1; Microsoft Word's own Accessibility
   Checker for Word files
3. **Content integrity**: the output is compared with the original (every page, word, link and
   picture, and the rendered look); a scanned page with no real text fails
4. **A person**: every AI or heuristic decision is a reviewable proposal, and every report ends
   with a WCAG-referenced checklist of what software can't judge (reading order, alt-text
   accuracy, table meaning, color-only information)

A result is reported as "passes automated checks", never as "compliant". Automated checks
can't tell whether alt text is accurate or whether table headers mean the right thing, so the
tool flags those for a person instead.

## Engineering highlights

- **Catching what validators miss.** Testing on real documents showed that text a screen
  reader hears could run words together ("CALIFORNIALEGISLATURE") while the file still passed
  veraPDF. We fixed the cause and now check every file for it.
- **Complex tables.** Tables with multi-row headers are rebuilt so a screen reader announces the
  right headers for each cell.
- **Government forms.** Fillable forms like IRS forms get field descriptions a screen reader can
  announce, and pass font checks.
- **Scanned pages.** OCR adds a searchable, screen-readable text layer and flags uncertain words
  for review.
- **Speed and reliability.** Most files finish in seconds, and if a connection drops the tool stops
  cleanly instead of producing a half-fixed file.
- **An accessible app.** The web app itself is built to WCAG 2.2 AA and tested with axe-core,
  keyboard-only use, and the NVDA and JAWS screen readers. Visitors can delete their file
  from the server right after downloading it.

## How it works

1. Upload a PDF, Word or PowerPoint file at [docremediator.com](https://docremediator.com) (or run it from the
   command line on a whole folder).
2. The tool fixes what it can, asks AI for alt text and descriptions, and validates the result.
3. A person reviews the judgment calls, clicks **Apply my decisions**, and downloads the file.
4. A report lists what was fixed, what was reviewed, and anything that still needs manual work.

## Built with

Python, veraPDF for independent PDF/UA validation, and Google Cloud Run.

---

Built by Matias Awdew and team. The sample and demo reports are fictional.
© 2026 Matias Awdew. All rights reserved.
