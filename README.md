# PeaceBridge

**Open AI for conflict-sensitive journalism across divides.**

PeaceBridge helps journalists in divided societies check their wording before they publish. It marks words that can inflame a conflict or spread hate, explains why, and offers calmer, accurate options. It never changes the text: the journalist decides.

It starts in Cyprus, in Turkish, Greek and English, and is built on peace journalism research and more than 20 years of bicommunal broadcasting.

**Live prototype:** https://claude.ai/artifact/L8dfwe1mvYMX8xLrgkoo28

## Three tools, one glossary

| Tool | What it does | Status |
|---|---|---|
| **Review** | A second read before publishing. Marks wording that can escalate conflict or spread hate (including hostile language about migrants, women and minorities), explains why and suggests accurate options. | Early prototype (rules only) |
| **Translate** | Carries news between Turkish, Greek and English and keeps local names and historical context, instead of picking one side's term. | Planned |
| **Connect** | Lets journalists from both communities ask each other questions and work together, each in their own language. | Planned |

All three are built on a **shared glossary** of contested terms and place names (for example Kokkina, which Turkish Cypriots call Erenköy), written and approved by journalists from both communities.

## What is in this repository

- `index.html`: the Review prototype. A single page with no build step and no server. Open it in any browser.
  - Rule-based checks for English, Turkish and Greek drafts
  - Explanations in all three languages
  - Detection of direct quotes and reported speech, so a source's words are never "corrected"
  - A searchable draft glossary of place names and contested terms
  - Made-up sample drafts, so it can be tried without real data

Everything runs in the browser. No text is sent anywhere.

## Run it

Download `index.html` and open it in a browser. Nothing to install.

## Principles

- **It never edits.** Nothing changes unless the journalist picks an option. Nothing is blocked, scored or reported.
- **Quotes stay quotes.** It tells the journalist's own words apart from what a source said, and never suggests changing a direct quote.
- **It explains.** Every mark gives the reason, so journalists learn the pattern over time.
- **Local people decide the words.** The glossary and examples come from journalists in both communities.
- **Drafts stay private.** The full tool will use open-weight models that a newsroom can run on its own server.
- **Never used against journalists.** It will not be used to rank, report or punish anyone.

## Status and roadmap

This is an early rule-based prototype, **not yet tested with journalists**. The sample texts are made up and the glossary entries are drafts for discussion.

Planned (12 months, from June 2027):

1. Co-design workshops with Turkish Cypriot and Greek Cypriot journalists: label real examples, agree the rules, start the shared glossary.
2. Build Review as an open-source web editor and browser add-on on open-weight models.
3. Build Translate on the glossary and pilot all three tools with newsrooms on both sides.
4. Add coverage of migration and gender, and publish the code, the labelled dataset, the glossary and a free training guide.

## Background

- *Peace Journalism: A Practical Handbook for Journalists in Cyprus* (2017, trilingual): https://www.peacejournalismcy.net/
- Responsible journalism guide (2023) and *Information Pollution and Digital Traps* (2024): https://www.sorumlugazetecilik.net/

## Contributing

Journalists, translators and researchers are welcome, especially people who can review glossary entries in Greek or Turkish. Open an issue to propose a term, report a wrong flag or suggest a rule.

## License

Code: [GNU AGPL-3.0](LICENSE). Anyone may use, study and adapt PeaceBridge, but versions they share or run as a service must stay open under the same license and keep the author's credit.

Glossary and documentation: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Copyright (c) 2026 Vasvi Çiftçioğlu.

## Author

Vasvi Çiftçioğlu, journalist and peace journalism researcher, Cyprus.
