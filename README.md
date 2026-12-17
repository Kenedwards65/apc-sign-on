# APC Sign-On Sheet Generator (v2)

Rebuild of the GitHub Pages "APC Roster Analyser" sign-on generator
(https://kenedwards65.github.io/apc-roster/), same daily sign-on sheet layout.

## Use
1. Open `index.html` in Edge or Chrome (online, for the PDF/Excel libraries).
2. Load `APC Roster Master*.xlsx`. The Con Roster and Mnt Roster sheets are read
   by name pattern, so new roster files work without code changes.
3. Pick project(s), roster type, subcontractor filter, travel days, format.
4. Pick a date or a range (max 14 days), enter the PM/Supervisor and Safety Advisor.
5. Check the review step. A warning appears if the roster TOTAL row for a project
   disagrees with the people listed for that day.
6. Generate: PDF (same layout as the original sheet), Excel, or a print page.

Nothing is uploaded: the roster is read in the browser.

## What is the same as the old one
- Sign-on sheet layout: header block, PERSONS PRESENT declaration, sign-on/sign-off
  columns, hydro/AOD test block, APC Incident Notifications block.
- Work day = day cell is a number 1-50. Travel days (Fly In, Fly Out, Dri In/Out,
  AM/PM variants, F2F) are off unless ticked.
- Roster type (Con/Mnt/Both), subcontractors (include / exclude / only), single day or range.
- Subcontractor detection by the same role keywords.

## What changed
- Columns are found from the header labels, not fixed positions, so moved columns
  and renamed sheets still work.
- Row numbers with decimals (inserted rows such as 291.1) are read. The old upload
  parser dropped these, which lost 7 of 15 P2424 people on 16 Dec 2026.
- The roster TOTAL row is used as a cross-check.
- Bracketed nicknames are removed from names: "Ben (Nnaekezie) Ndenojuo" -> "Ben Ndenojuo".

## Not carried over
- Shared roster in JSONBin and the admin PIN upload. Each user loads their own file.
- Word (.docx) output. PDF, Excel and print page cover the same sheet.
- Saved "same roster, new project" shortcut (start again from step 1 instead).

## Testing done
Tested in the browser with the 20261201 roster:
- P2424, Wed 16 Dec 2026: 15 people, matches the roster TOTAL row (15).
- P2424, Sun 20 Dec 2026: 15 work-day people + 2 fly-ins = roster TOTAL 17, no warning.
- PDF builds (2 pages for 15 staff), Excel builds, print page builds.
- Not yet checked: visual check of the PDF against a paper sheet; printing.
