<!-- PR for OpenCTI-Platform/opencti — base: master, head: loka0001:fix/arabic-script-pdf-export
     Title (Conventional Commits, required): fix(frontend): render arabic-script text in pdf exports (#20778)
     IMPORTANT: OpenCTI requires signed commits. Re-sign the commit before pushing (see TRACKER). -->

Closes #20778

### What was wrong
`detectLanguage` (`utils/htmlToPdf/utils/pdfFonts.ts`) moves away from Roboto only for Japanese and Korean. Roboto has no Arabic-script glyphs (0 of the 196 assigned code points in U+0600–U+06FF), so Arabic and Persian text exports as empty boxes. Every PDF path goes through this function: entity content export, FINTEL reports (`htmlToPdfReport`) and the FINTEL design preview.

### Change
- When the content contains Arabic-script characters (Arabic, Supplement, Extended-A/B and presentation-form blocks), `detectLanguage` returns **Vazirmatn**. Two font files are added (Regular/Bold, ~120 KB each, OFL-1.1, already on the allowed list in `verify-licenses`).
- Why Vazirmatn rather than Noto Sans Arabic: Noto Sans Arabic has no Latin glyphs. In a CTI report, the IP addresses, hashes and actor names that sit next to Arabic text would turn into boxes. Vazirmatn's Latin glyphs come from Roboto, so mixed reports look the same as today. Measured with fontkit, it covers Arabic, Persian, Urdu, Pashto and Kurdish letters, plus both Arabic-Indic digit sets. Gaps: mainly Sindhi letters and some rare marks (77 of 196 code points in U+0600–U+06FF).
- `italics`/`bolditalics` map to the upright faces. pdfmake throws `Font '…' in style 'italics' is not defined` when a style is missing, so without the mapping any `<em>` in an Arabic report would abort the export. (Side note: `NotoSansJp`/`NotoSansKr` define no italics, so Japanese/Korean content with italics can fail the same way today. Happy to fix that in a separate PR.)

### Not in this PR
Right-to-left layout. pdfmake has no bidi support, so the spacing and word order where RTL and LTR runs meet are still off (see the "after" image). The issue already scopes this as a follow-up. Glyphs render correctly shaped now, but a full fix needs bidi reordering before layout.

### How to test
- Unit: `yarn vitest run src/utils/htmlToPdf` → 155 passed. The new `pdfFonts.test.ts` covers Arabic, Persian, Urdu, presentation forms, Arabic mixed with Latin indicators, Latin-only (stays Roboto), CJK (unchanged), and the four styles being defined. 6 of its tests fail without the change.
- ESLint is clean on the changed files. `tsc` reports no errors in them.
- Manual: export a report whose content contains `تقرير استخباراتي` or `گزارش تهدید` to PDF. Before/after renders (pdfmake 0.3.15, same fonts):

| Before (Roboto) | After (Vazirmatn) |
|---|---|
| ![before](ATTACH before-roboto.png) | ![after](ATTACH after-vazirmatn.png) |

I used an AI coding assistant while working on this, and reviewed and tested the change myself. Arabic is my native language, and I checked the rendered output by reading it.
