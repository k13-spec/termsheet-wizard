# Termsheet Wizard

Interactive INR DCM / private credit deal parameter wizard. Answer a short series of
questions about a deal — entity status, ownership (IOCC/FOCC), currency, end use,
investors, coupon, security, tenor, rating — and get the required terms instantly:
permitted vs blocked instrument formats, mandatory terms, investor-specific
constraints, regulatory warnings, and structuring notes. Output is printable to PDF.

**Live app:** https://k13-spec.github.io/termsheet-wizard/

## Running locally

No build step, no dependencies — download `index.html` and open it in any browser.

## Notes

- Rules encoded as of **23 July 2026** (reflecting the Feb'26 ECB regime under the
  FEM (Borrowing & Lending) (First Amendment) Regulations 2026, the RBI Credit
  Facilities Amendment Directions 2026 on acquisition financing, the discontinuation
  of VRR w.e.f. 1 Apr 2026, and the Jan'26 HVDLE amendment).
- Deal presets are saved in your browser's local storage — they never leave your machine.
- The "Live from Roam" layer is optional and only activates against a local
  knowledge-base bridge; without it the app runs on its built-in rules.

## Disclaimer

This tool encodes working market knowledge for structuring discussions. It is not
legal, regulatory, or investment advice — verify all terms against current
regulations and counsel before relying on them.
