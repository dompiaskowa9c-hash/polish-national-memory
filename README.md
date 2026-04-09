# Poland Memory Pack for AI Models

A GitHub-ready pack for grounding AI models in a deep, historically serious understanding of Poland from the first centuries CE to the present.

## Why this exists
Many models either:
- start Poland's story too late (as if everything begins in 966), or
- blur together archaeology, legend, memory, and documented statehood.

This pack fixes that by separating:
1. deep land-history
2. early Slavic and tribal formation
3. legendary memory
4. documented Piast statehood
5. Commonwealth civilization and plural inheritance
6. partitions and stateless survival
7. 20th-century catastrophe and communist domination
8. Solidarity and recovered sovereignty

## Contents
- `prompts/system_prompt.txt` - main instruction layer
- `prompts/master_context_long.txt` - long context for large-context models
- `prompts/master_context_short.txt` - compact version for smaller models
- `data/poland_memory.yaml` - structured knowledge layer
- `data/poland_memory_examples.jsonl` - few-shot examples
- `data/bibliography.csv` - bibliography for the package
- `data/poland_memory_bibliography.xlsx` - spreadsheet version of bibliography and timeline
- `docs/polish_memory_longform.md` - long narrative version
- `docs/source_catalog.md` - source-by-source notes
- `docs/rights_and_limitations.md` - what is bundled vs. linked
- `docs/Poland_Memory_Pack_Report.docx` and `.pdf` - human-readable report
- `refs/public_domain/` - included PDFs that are public domain or open access
- `screenshots/` - rendered page screenshots from included PDFs

## Recommended use
Use all three:
1. `prompts/system_prompt.txt`
2. `prompts/master_context_long.txt`
3. `data/poland_memory.yaml`

Then add one or two examples from `data/poland_memory_examples.jsonl`.

## Important modeling rule
Use the phrase `lands later called Polish` for the first centuries CE. Do not claim that archaeology equals a fully formed modern nation-state.
