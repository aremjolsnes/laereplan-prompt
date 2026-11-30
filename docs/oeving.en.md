# Rehearsal: run the demo step by step

This is a practical guide to [demomanus.en.md](demomanus.en.md). It tells you what to do at each point, and where to do it. Use it when you rehearse, or as a cheat sheet during the meeting.

You need three things:
- **VS Code** for the terminal and the files.
- **The browser** for sparql.mjolne.com.
- Optionally **Mobsidian**, to have the script open on the side.

## Before you start (10 minutes before)

1. **Open the project in VS Code:** Choose **File → Open Folder…** and then `C:\Users\AMJ\git\grep-sandkasse\laereplan-prompt`.
2. **Open a terminal:** Choose **Terminal → New Terminal**. The terminal opens at the bottom of the window. **Check that the prompt ends with `laereplan-prompt>`.** If it says something else, for example `grep-jena-fuseki>`, type:
   ```
   cd C:\Users\AMJ\git\grep-sandkasse\laereplan-prompt
   ```
3. **Make the text larger,** so that it is readable when you share the screen: Press Ctrl+Shift+P, type `zoom in` and choose **View: Zoom In** a couple of times.
4. **Wake up the Fuseki machine:**
   ```
   curl.exe -s "https://grep-fuseki-v3.fly.dev/ds/query?query=ASK%7B%7D"
   ```
   The answer should contain `"boolean" : true`. In PowerShell you must type `curl.exe`, not `curl`.
5. **Check that the API key is set:**
   ```
   python -c "import os;print(bool(os.environ.get('ANTHROPIC_API_KEY')))"
   ```
   It should say `True`. The packages are in the ordinary Python installation, so you do not need a venv.
6. **Get the browser ready:** Open sparql.mjolne.com, log in and choose the endpoint **Sandkassen** (the sandbox). The four tabs should be ready.
7. **Rehearse in Teams:** Start a meeting with just yourself (**Meet now**) and share the screen.

## Point 1: The problem (talk only)

You do not need to show anything here. Follow the script.

## Point 2: The curriculum excerpt (the browser)

1. Go to the tab **«CONSTRUCT: LP-utsnitt MAT0015»** and press **Kjør** (Run).
2. Scroll through the Turtle text. Show the curriculum, the competence aims, the verbs with Udir's explanation, and `bygger-paa`.

## Point 3: From excerpt to prompt (VS Code)

### a) Show the prompt for pupil A (mathematics year 10)

1. Click in the terminal and run:
   ```
   python lag_prompt.py --vurdering eksempler/mat0015-elev-a.json --lagre demo/mat0015-elev-a.prompt.txt
   ```
   After a few seconds it should say `Skrev demo/mat0015-elev-a.prompt.txt`.
2. Open the file. You can Ctrl+click the file name in the terminal, or open the folder `demo` in the file explorer on the left.
3. Show the three parts. Use Ctrl+F to jump between them:
   - `=== SYSTEM ===` at the top: the role and the rules the model must follow.
   - `<laereplanutsnitt>`: the excerpt, turned into Markdown.
   - `<vurderingsdata>` at the bottom: the pupil's assessments, where each assessment refers to competence aims by code.
4. You can also open `eksempler/mat0015-elev-a.json`. It shows what the assessment data looks like before it is put into the prompt.

### b) Send the prompt to the model

1. Go back to the terminal and run:
   ```
   python lag_prompt.py --vurdering eksempler/mat0015-elev-a.json --kall
   ```
2. The answer streams into the terminal for about a minute. Talk while it comes, as the script suggests. The number of tokens and the cost are at the bottom.
3. If you want to show a nicely formatted answer, open `demo/mat0015-elev-a.svar.md` and press Ctrl+Shift+V for preview. It is a saved answer from an earlier run.
4. **If the network or the API fails,** show the saved answer instead.

### c) The date matters

```
python lag_prompt.py --vurdering eksempler/mat0015-elev-a.json --dato 2025-03-01
```

Show the warning at the top of the output. It says that the curriculum is now MAT01-05, and that none of the pupil's aims are in the excerpt. You do not need to show the rest of the prompt.

### d) Common core subject in a vocational education programme: pupil C in mathematics 1P-Y, Technology and industrial production (Vg1)

```
python lag_prompt.py --vurdering eksempler/mat1129-elev-c.json --kall
```

Point to the suggestions under «Neste steg» (next steps) that refer to KM224, KM223 or KM242. These are year 10 aims in the old curriculum MAT01-05. This is the deviation in `bygger-paa`.

### Optional: a cheaper model

```
python lag_prompt.py --vurdering eksempler/mat1129-elev-c.json --kall --modell sonnet
```

Sonnet gives almost as good answers at less than half the price. The cost is at the bottom of the output. See [kostnad.en.md](kostnad.en.md).

## Point 4: Full-text search (the browser)

Run the tabs **«Fritekst-søk: statistikk»** and **«Fritekst kildekritikk»**. Check that the endpoint is **Sandkassen**. `text:` does not exist in Prod.

## Point 5: ESCO (the browser)

Run the tab **«ESCO-ferdigheter koblet til KM8644»**. It gives 8 skills and knowledge concepts with Norwegian names.

## Points 6 and 7: Limitations and next steps (talk only)

Follow the script. If Johan has questions about the price, show [kostnad.en.md](kostnad.en.md).

## Practical tips

- **Share the whole screen** in Teams, not just one window. Then you can switch between VS Code and the browser with Alt+Tab without sharing again.
- **Arrow up** in the terminal brings back the previous command.
- **Time yourself** when you rehearse. The whole demo is meant to take about 30 minutes, and each `--kall` takes about a minute.
- **Backup files:** The folder `demo/` has ready-made prompts and answers from Opus, Sonnet and Haiku. Nothing in the demo depends on the network or the API working there and then, except the calls themselves.
