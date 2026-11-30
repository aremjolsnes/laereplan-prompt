# Demo script: Grep as a knowledge graph for AI on assessment data

About 30 minutes with screen sharing. The main track is common core subjects and general studies: the curriculum excerpt and the prompt. ESCO is only a short side glance.

All the pupil data in the demo is fictitious.

What you do and where, step by step: see [oeving.en.md](oeving.en.md).

## Before the meeting

- [ ] **Wake up the Fuseki machine** 2–3 minutes before the meeting. It sleeps when nobody uses it, and the first query can take half a minute:
      `curl -s "https://grep-fuseki-v3.fly.dev/ds/query?query=ASK%7B%7D"`
- [ ] Open a terminal in `laereplan-prompt` and check that `ANTHROPIC_API_KEY` is set (the packages are in the ordinary Python installation, no venv): `python -c "import os;print(bool(os.environ.get('ANTHROPIC_API_KEY')))"`
- [ ] Open sparql.mjolne.com with the tabs below (points 2, 4 and 5) ready.
- [ ] Large font in the terminal. Keep `demo/` open in the editor as a backup: it has ready-made prompts and answers in case the network or the API fails.

## 1. The problem (3 min)

- The question was whether Udir has a knowledge graph for curriculum data. The answer is «yes and no»: the Grep data is RDF, but without an ontology that ties it together, and the ontologies are not in any repository.
- The sandbox is an attempt to show what it takes: an ontology (`udir:`), normalised periods, derived types, SKOS, links to EU vocabularies and a full-text search. Everything is reloaded from Grep every night.
- The link to what you are doing: **a prompt built from assessment data and the relevant part of the curriculum.** The hard part is «the relevant part». That is what the sandbox solves.

## 2. The curriculum excerpt (5 min)

In sparql.mjolne.com, the endpoint «Sandkassen» (the sandbox): run `laereplanutsnitt.rq` for `MAT0015` (mathematics year 10).

Show in the result:
- **The chain** subject code → teaching subject → curriculum and competence aim set, chosen by the **date**. The subject code is what the school's systems have. The curriculum is what the model needs.
- **The competence aims** with core elements, basic skills and interdisciplinary topics.
- **The verbs** with Udir's explanation. «Utforske» (explore) means something different from «bruke» (use), and the model must know that.
- **The explanation of the aim** (didactic support) for KM13328 and KM13323.
- **Builds on**: the aims from years 8 and 9 that an aim builds on.

Point: this is 30 kB, not the whole curriculum framework. It fits in one prompt, and everything has a code that can be checked.

## 3. From excerpt to prompt (12 min, the main part)

In the terminal, in `laereplan-prompt`:

**a) Show the prompt for pupil A (mathematics year 10)**

```
python lag_prompt.py --vurdering eksempler/mat0015-elev-a.json --lagre demo/mat0015-elev-a.prompt.txt
```

Open the file. Show the three parts: the system prompt (the role and the rules), the excerpt as Markdown and the assessment data as JSON. Point out that the assessments refer to competence aims by **code**. That is the link that makes the rest possible.

**b) Send it to the model**

```
python lag_prompt.py --vurdering eksempler/mat0015-elev-a.json --kall
```

While the answer comes: notice that the model refers to codes, that it distinguishes between what the data shows and what it interprets, and that it suggests going back to aims from earlier year levels (from «Bygger på», builds on). No grade.

**c) The date matters**

```
python lag_prompt.py --vurdering eksempler/mat0015-elev-a.json --dato 2025-03-01
```

The same subject code, but now MAT01-05 (from 2020) applied, and not MAT01-06 (from 1 August 2026). The script warns that none of the pupil's aims are in the excerpt. An assessment must be read against the curriculum that applied when it was given.

**d) Common core subject in a vocational education programme: pupil C in mathematics 1P-Y, Technology and industrial production (Vg1)**

```
python lag_prompt.py --vurdering eksempler/mat1129-elev-c.json --kall
```

Point: the pupil cannot rearrange formulas (KM320, interpret and use formulas). «Bygger på» points back to year 10 (KM224, sets of equations), and the model can use it to suggest what should be revised.

Honest note: the 1P-Y aims (MAT08-01) point to year 10 aims in **MAT01-05**. That is right for those in Vg1 now, but not for the year groups after them.

**Extra if there is time: pupil B in natural science year 10** (`eksempler/nat0021-elev-b.json`). Natural science has many explanations of the aims.

## 4. Full-text search (3 min)

In sparql.mjolne.com, the endpoint **«Sandkassen»**. The full-text index, `text:` and `udir:` do not exist in Prod.

```sparql
SELECT ?km ?tekst ?score WHERE {
  (?km ?score) text:query (udir:bokmaalTittel "statistikk") .
  ?km a u:kompetansemaal_lk20 ;
      u:tilhoerer-laereplan d:MAT01-06 ;
      udir:bokmaalTittel ?tekst .
} ORDER BY DESC(?score)
```

Point: Norwegian stemming («modellering» finds «modeller»). Useful when assessment data has free text but no codes: then you can find candidate aims and let a human choose.

Also try `"kildekritikk"` (source criticism) without the curriculum filter (16 hits across subjects).

## 5. ESCO, briefly (2 min)

All 223 current Vg3 curricula in vocational education have competence aims linked to ESCO skills, 23,940 links in all, proposed by a language model and checked with random samples. This one is also run in «Sandkassen».

```sparql
SELECT ?relasjon ?ferdighet ?type WHERE {
  d:KM8644 ?r ?f .
  ?f a esco:Skill ; skos:prefLabel ?ferdighet ; esco:skillType/skos:prefLabel ?type .
  VALUES ?r { skos:closeMatch skos:narrowMatch skos:broadMatch skos:relatedMatch }
  BIND(STRAFTER(STR(?r), "#") AS ?relasjon)
} ORDER BY ?relasjon ?ferdighet
```

Common core subjects and general studies ↔ ESCO is on the list of ideas (via ISCED-F and knowledge concepts). It has not been done.

## 6. Limitations (3 min)

- The excerpt only applies to **LK20**. Subject codes without an LK20 curriculum (private school codes, UPF and trials) give an empty answer. This is intended in Grep.
- **Builds on** is registered for many curricula, including vocational ones, but not for all. 13 current curricula point to aims in expired versions, among them 1P-Y, 2P and history. Probable cause: the primary and lower secondary curricula got new versions on 1 August 2026, and the pointers from upper secondary were not updated.
- **The explanation of the aim** exists for around 400 aims in 77 curricula, most of them in mathematics and natural science.
- The sandbox is an experiment, not a service from Udir. It runs on a small machine and can be slow the first time.
- **Real pupil data** sent to a language model requires a clarified legal basis for processing, a data processing agreement and a privacy assessment.

## 7. Next steps (2 min)

- **Your own data:** What does your assessment data look like? Does it have codes for competence aims, or only free text? An anonymised or fictitious example in your format is the natural next step.
- **A user of your own in the workbench** has been made, with tabs for the queries above.
- **As a tool for an AI agent:** The excerpt can be offered as an MCP tool, so that an agent fetches the right curriculum for a subject code and date itself. We have an earlier prototype of this.
- The code is in the repositories `laereplan-prompt` (this script) and `grep-jena-fuseki` (the sandbox, open).
