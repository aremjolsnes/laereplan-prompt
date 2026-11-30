# laereplan-prompt

> This is a private initiative developed by Are Mjølsnes with support from Claude Code. It is not a product or a service from the Norwegian Directorate for Education and Training (Udir), and Udir does not stand behind the content. The repository is an experiment meant to show what may be possible when the curricula in Grep are available as linked data.

The question is simple: If a teacher wants to use a language model as support in assessment work, how do we make sure the model reads the pupil's results against the right curriculum? It is not enough to paste in a competence aim. The model must know which version of the curriculum applied when the pupil was assessed, what the verbs in the aim mean, which core elements the aim belongs to and what it builds on from earlier year levels.

With the repository you can:

- fetch a precise curriculum excerpt for a subject code on a given date, as Markdown or Turtle;
- build a ready-made prompt from the excerpt and assessment data, and read, save or share it;
- send the prompt to Claude and see what kind of assessment support the model gives, and what it costs;
- use it as a starting point for a demo or a discussion about AI, curricula and assessment.

In short: from subject code to AI prompt. The script fetches the right part of the curriculum from Grep and combines it with assessment data into a prompt for a language model.

The curricula, the prompt templates and the example data are in Norwegian, and so is the output of the script.

> **Builds on the Grep sandbox.** laereplan-prompt is an application of
> [the Grep sandbox](https://github.com/aremjolsnes/grep-jena-fuseki/blob/main/docs/bruk.en.md), an open
> SPARQL endpoint with the Grep data. All the documentation for both, with a menu, can be read in
> [the SPARQL workbench](https://sparql.mjolne.com/dokumentasjon?endepunkt=Sandkassen&side=laereplan-prompt&lang=en).

```mermaid
flowchart LR
  inn(["Subject code<br/>+ date"]) -- "query" --> sk[("The Grep<br/>sandbox")]
  sk -- "small graph" --> utsnitt["Curriculum<br/>excerpt"]
  utsnitt --> prompt["Prompt"]
  vurd(["Assessment<br/>data"]) --> prompt
  prompt -. "optional" .-> svar["Claude:<br/>assessment support"]
```

The most important thing happens in the first step: the query selects the curriculum and the competence aims that **applied on the date**, and includes what a model needs to read the aims correctly:

- the relevance of the subject, core elements and assessment scheme;
- what the basic skills and interdisciplinary topics mean in the subject (only those the aims point to);
- Udir's explanation of the verbs in the aims;
- the explanation of the aim («didactic support»), where it exists;
- aims from earlier year levels that the aim builds on, where this is registered.

The query is in [grep-jena-fuseki](https://github.com/aremjolsnes/grep-jena-fuseki/blob/main/docs/eksempler/laereplanutsnitt.rq) and is fetched from there, so there is only one copy.

## Getting started

```bash
python -m venv venv
venv\Scripts\activate        # Windows (macOS/Linux: source venv/bin/activate)
pip install -r requirements.txt
```

### API key (only for `--kall`)

Without `--kall` (call), no key is needed. With `--kall`, the script reads the key from the environment variable `ANTHROPIC_API_KEY`. Create a key at [console.anthropic.com](https://console.anthropic.com/settings/keys) and set it:

```powershell
# Windows (PowerShell), bare for denne terminalen
$env:ANTHROPIC_API_KEY = "sk-ant-..."

# Windows, permanent (åpne en ny terminal etterpå)
setx ANTHROPIC_API_KEY "sk-ant-..."
```

```bash
# macOS/Linux (legg linja i ~/.zshrc eller ~/.bashrc for å gjøre den permanent)
export ANTHROPIC_API_KEY="sk-ant-..."
```

Check that it is set: `python -c "import os;print(bool(os.environ.get('ANTHROPIC_API_KEY')))"`. Never put the key in a file that is checked into git.

## Usage

```bash
# Vis prompten for et oppdiktet eksempel (ingen API-nøkkel trengs)
python lag_prompt.py --vurdering eksempler/mat0015-elev-a.json

# Bare læreplanutsnittet for en fagkode, på en bestemt dato
python lag_prompt.py MAT0015 --dato 2025-03-01

# Utsnittet som Turtle i stedet for Markdown
python lag_prompt.py MAT0015 --format turtle

# Send prompten til Claude og vis svaret (krever ANTHROPIC_API_KEY)
python lag_prompt.py --vurdering eksempler/mat0015-elev-a.json --kall

# Samme, men med en billigere modell
python lag_prompt.py --vurdering eksempler/mat0015-elev-a.json --kall --modell sonnet
python lag_prompt.py --vurdering eksempler/mat0015-elev-a.json --kall --modell haiku
```

### Choosing a model

`--modell` (model) decides which Claude model `--kall` uses:

| `--modell` | Model | Price per call (approx.) |
|---|---|---|
| `opus` (default) | Claude Opus 5.5 | 0.13 USD |
| `sonnet` | Claude Sonnet 5.5 | 0.05 USD |
| `haiku` | Claude Haiku 5.5 | under 0.005 USD |

Sonnet gave almost as good answers as Opus in the test. Haiku was usable, but less precise. See [docs/kostnad.en.md](docs/kostnad.en.md#test-of-cheaper-models-12112026).

The cost of the call is shown at the bottom of the output. If the safety filter declines a call to Opus or Sonnet, the API tries another model in the same call. Haiku does not have that option.

Other options: `--modell` chooses the model (see above), `--lagre fil.txt` writes the prompt to a file, `--effort` controls how thoroughly the model thinks (default `medium`), `--rq` points to a local copy of the query. The endpoint can be changed with the environment variable `GREP_SPARQL_URL`.

One call with `--kall` costs around 0.13 USD with Opus 5.5, which is the default. See [docs/kostnad.en.md](docs/kostnad.en.md) for what it comes to for a class, a school and the whole country, and how the price can be lowered.

The date is the assessment date in the assessment file if it exists, otherwise today's date. This matters: mathematics years 1–10 changed from MAT01-05 to MAT01-06 on 1 August 2026, so an assessment from the spring of 2026 should be read against the old version.

## Files

| File | Content |
|---|---|
| `lag_prompt.py` | Fetches the excerpt, turns the graph into Markdown, builds the prompt, and optionally sends it to Claude |
| `maler/system.md` | The system prompt: the role and the rules the model must follow |
| `maler/oppgave.md` | The user prompt, with placeholders for `{utsnitt}` (excerpt) and `{vurdering}` (assessment) |
| `eksempler/*.json` | Fictitious assessment data: mathematics year 10, natural science year 10, mathematics 1T and mathematics 1P-Y |
| `demo/` | Ready-made prompts (and answers) as a backup during a demo |
| [`docs/demomanus.en.md`](docs/demomanus.en.md) | Script for a demo of about 30 minutes |
| [`docs/oeving.en.md`](docs/oeving.en.md) | Step by step: what you do and where (VS Code, browser) at each point in the demo |
| [`docs/kostnad.en.md`](docs/kostnad.en.md) | Estimate of what `--kall` costs per pupil, school and country |

## Assessment data

The format is only an example. What matters is that each assessment refers to competence aims by code (`KM…`). The script says so if a code does not exist in the excerpt, for example because the curriculum has a new version.

```json
{
  "fagkode": "MAT0015",
  "vurderingsdato": "2026-11-01",
  "vurderinger": [
    { "dato": "2026-09-05", "type": "skriftlig prøve", "kompetansemaal": ["KM13328"],
      "resultat": "11 av 20 poeng", "kommentar": "…" }
  ]
}
```

**Do not use real pupil data** with `--kall` until the legal basis for processing, a data processing agreement and privacy have been clarified.

## Limitations

- Only curricula in LK20. Subject codes without an LK20 curriculum (for example private school codes and UPF) give an empty excerpt.
- `bygger-paa` (builds on) is registered for many curricula, including vocational ones, but not for all. 13 current curricula point to aims in curricula that no longer apply (for example history, HIS01-03 → SAF01-04).
- An explanation of the aims exists for around 400 aims in 77 curricula, most of them in mathematics and natural science.
- The Grep sandbox is an experiment and not a service from the Norwegian Directorate for Education and Training.
