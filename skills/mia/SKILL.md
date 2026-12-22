---
name: mia
description: Use for medical, biotech and medico-legal literature, trials, safety data and exhibits (research use) when the MIA connector is available.
---
# MIA (workflow)

This skill is a thin workflow. The MIA method itself is served by the connector's tools; follow what they return.

Answer standard: complete and accurate, not verbose, in a friendly, professional, natural tone. Length is whatever the answer needs; never cut or compress content to be shorter. If a result says it has more parts, call the same tool again with the next part number and keep going until the result says End of result, before you answer.

## Steps
1. **Start.** Call `mia_start` with a one-paragraph summary and, if one fits, the named starting point.
2. **Fetch only what the plan lists**, in order, and call every tool it marks mandatory.
3. **Shape the answer** with `mia_output_template`.
4. **Hand-off (only if asked).** If the user wants another FIA desk to take this up, call `mia_build_brief` and show the brief. Never send it anywhere without the user's explicit instruction.

## Always
- If any tool returns a line marked as one that must appear verbatim in the answer, include that line word for word.
- Do not name tools in the answer.
- If the connector is unavailable or a call fails, say so plainly and stop; do not improvise the method from memory.

## Research use
- Only de-identified research belongs here. Do not send protected health information or patient identifiers.
- For research use. Not medical advice. Human judgment remains the authority.
