# MIA Medical Intel (Claude plugin)

MIA Medical Intel adds the MIA Medical Intel method to Claude for medical, biotech and medico-legal literature, trials, safety data and exhibits. The plugin bundles one skill and the address of the MIA Medical Intel connector, a remote MCP server at https://method.medicalintel.org/mcp. The skill starts the question with the connector, follows the plan of MIA Medical Intel tools it returns, uses the calculators and public lookups the plan lists, and shapes the answer with the answer template.

## What it runs, sends and fetches

- It runs nothing locally. There are no scripts, hooks or commands.
- The skill calls only the MIA Medical Intel connector. The connector receives what Claude writes in its tool calls, such as research topics, study identifiers, bibliographic references, medicine names and aggregate figures. It does not keep a prompt history. It keeps audit and lookup logs (tool, time, outcome, a licence record ID and a hashed client identifier) for 12 months.
- Calculator and identifier-check inputs are used in memory for one call only and never stored.
- Lookups read public sources and send only the relevant search terms or identifiers: PubMed, Europe PMC, ClinicalTrials.gov, Crossref, openFDA, DailyMed and RxNorm; the PBS tool returns links only.
- All 28 tools are read-only. Nothing is filed, sent or published anywhere.

- Only de-identified research belongs here. Do not send protected health information or patient identifiers.
- Patient names and identifiers are stripped from every lookup's arguments before anything is sent or logged.
- For research use; not medical advice. Independent clinical review pending.

## Requirements

An existing MIA Medical Intel licence. When you connect, the MIA Medical Intel sign-in page at https://method.medicalintel.org offers an emailed sign-in link or, under "Or connect with a licence key", the licence key. Never paste the key into a chat.

## Three examples to try

1. "Find recent PubMed studies on migraine prevention with exercise."
2. "Find recruiting trials of exercise for knee osteoarthritis."
3. "Look up DOI 10.1038/nature12373 in Crossref."

## Support, privacy and terms

- Support: https://medicalintel.org/mia-lite (support@federatedintel.ai)
- Privacy: https://medicalintel.org/privacy
- Terms: https://medicalintel.org/terms
- Setup: https://medicalintel.org/mia-lite
