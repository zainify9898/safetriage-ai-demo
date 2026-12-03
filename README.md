# SafeTriage-AI — Demo (static web page)

A single self-contained demo page so Amna can try the SafeTriage-AI triage flow in her
browser with **nothing to install** — no Python, no model download, no server.

## Open it

Just open `index.html` in any browser (double-click it), or serve the folder:

```bash
cd ~/workspace/safetriage-demo
python3 -m http.server 8123
# then open http://localhost:8123/
```

## What it does

- **Symptom box with 4 language tabs** — English, Urdu (اردو), Roman Urdu, Code-mixed —
  each with 3 one-tap sample cases (chest pain / breathing difficulty, fever + cough,
  mild headache).
- **On submit:** predicted acuity level 1–5 (colour-coded), a confidence percentage, a
  probability distribution across all 5 levels, and a **“human review recommended”** flag
  when confidence is below 0.70 (the same threshold the real system uses).
- **4-language comparison:** one complaint (“severe chest pain and difficulty breathing”)
  shown in all 4 languages, classified side by side.
- **Safety notice** on the page: academic demo only, not clinically validated, never for
  real patients — human clinicians decide.

## Honest demo — read this before sharing

The real SafeTriage-AI (https://github.com/zainify9898/SafeTriage-AI) is a research
prototype: a fine-tuned XLM-RoBERTa model (1.1 GB) that runs locally as a Streamlit app.
It cannot run inside a static page.

This demo therefore uses a **transparent keyword-rule engine** (see the `RULES` table in
`index.html`) instead of the real model, and the page says so clearly (“DEMO VERSION” badge
+ “How this demo works” section). The levels, the 0.70 human-review threshold, and the
4-language comparison mirror the real system; the predictions themselves are
rule-based approximations, not model outputs.

## Sharing

The page works fully offline from the single file (no external fonts, scripts, or API
calls). To share it with Amna, host the file on any static host (e.g. GitHub Pages /
Vercel) or send the file itself — do **not** present it as the real model.

Built Dec 3, 2026 for Muhammad Zain Ul Islam.
