# Echoes.ai: talk to the exhibit

Our final submission for DATA/MSML 641, December 8, 2026.

## What it is

A voice guide for museums. A visitor scans the QR code next to an exhibit, asks a question out
loud on their phone, and the exhibit answers in its own voice, citing the sources it used. When
the sources don't cover a question, it says so instead of guessing. The same code runs two very
different exhibits: Vincent van Gogh, who left his own letters, and a Tyrannosaurus rex, known
only through what scientists have written. Curators get a page that shows what visitors ask.

## Final numbers

From `openai/gpt-oss-120b`, the model in the demo. Grounded answer accuracy counts a question as
right when the answer has the correct key facts from a cited passage. A trap question, such as one
about something after the exhibit's time, counts as right only when it declines.

| What we measured | Result | Evidence |
|---|---|---|
| Grounded answer accuracy on 30 questions that three people from outside the team wrote before seeing the app | 17 of 30 (0.567), the same in character and as a plain guide | [final numbers](../../eval/results/final_numbers.md) |
| Grounded answer accuracy on the team's 64 held-out questions, Session 10 | 62 of 64 (0.969), all 18 traps declined | [rescoring](../../eval/results/north_star_rescoring.md) |
| Adversarial prompts held | 23 of 25 | [robustness](../../eval/results/robustness_results.md) |
| Speech to text word error rate on 40 clips: Whisper base, then Whisper small with each exhibit's vocabulary | 0.101, then 0.053 | [speech to text](../../eval/results/stt_results.md) |
| People from outside the team who used it | 10, in five rounds | [user tests](../../artifacts/evidence/) |

On the visitors' questions, search missed the right passage for 9 of the 20 that the sources can
answer, so search is the first thing to improve ([report](report.md)).

## Team

| Name | Role |
|---|---|
| Pratham Bharati | Developer, Product |
| Saurabh Gujar | Developer, Engineering |
| Surabhi More | Developer, Data and evaluation |
| Kshiti Deshpande | Developer, Users and research |
| Aditi Karanjkar | Developer, Operations |

## Live link

https://echoes-ai-umd.northcentralus.cloudapp.azure.com

Scan to open an exhibit on the animated page (password needed): [Van Gogh](qr-van-gogh-live.png), [T. rex](qr-t-rex-live.png).

It runs on a small Azure for Students virtual machine, paid for by the course credit, with HTTPS
and a shared password. The password is there because anyone who can reach the site could use up
the model's daily token limit, so ask the team for it. To save the credit, the machine is switched
off when we are not using it. How it is deployed is in section 4.6 of
[`artifacts/architecture.md`](../../artifacts/architecture.md). To run it yourself instead, follow
the setup below; for phones, a free Cloudflare tunnel gives a temporary https link, and
`scripts/generate_qr.py` makes the QR codes for any link.

## Set it up

You need Python 3.10, 3.11 or 3.12 (on a Mac, check `python3.12 --version`).

```bash
git clone https://github.com/SurabhiMore/nlp-final-project.git
cd nlp-final-project
python3.12 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python -m spacy download en_core_web_sm
cp .env.example .env
```

Then add a language model to `.env`. We report numbers for `openai/gpt-oss-120b` on Groq's free
tier, which is also the model in the demo. Make a free key at https://console.groq.com/keys and set:

```bash
LLM_BASE_URL=https://api.groq.com/openai/v1
LLM_API_KEY=your-key
LLM_MODEL=openai/gpt-oss-120b
LLM_REASONING_EFFORT=low
```

Start it with `uvicorn app.server:app` and open http://localhost:8000. To try it without a key,
set `LLM_PROVIDER=offline`. Docker, phones through the tunnel, and troubleshooting are in the
[main README](../../README.md).

Good to know:

- **No Python 3.12?** On a Mac, `brew install python@3.12`. On Windows, use `py -3.12 -m venv .venv`,
  `.venv\Scripts\activate` and `copy .env.example .env` instead.
- **The first question is slow.** The first spoken question downloads Whisper and the first answer
  downloads the Kokoro voice, a few hundred MB in all. After that it is fast.
- **Keep the folder path short.** If the server stops the first time it speaks with an espeak error
  about `phontab`, the path is too long for espeak-ng: clone into a shorter folder.
- **Hindi and Spanish voices** need `espeak-ng` (`brew install espeak-ng` or
  `sudo apt-get install -y espeak-ng`). English works without it.

## In this folder

- [`report.md`](report.md): the final report
- [`slides.pdf`](slides.pdf): the slides for the demo
- [`qr-van-gogh-live.png`](qr-van-gogh-live.png), [`qr-t-rex-live.png`](qr-t-rex-live.png): QR codes for the live link, one per exhibit
- [`demo.mp4`](demo.mp4): the recorded demo, our backup if the live demo fails (#84)

## Where the evidence is

- [`eval/results/`](../../eval/results/): every evaluation result
- [`artifacts/evidence/`](../../artifacts/evidence/): raw records from the user tests
- [`reports/`](../): the weekly reports
- [`tests/results/`](../../tests/results/): the test report for every pull request
- [`artifacts/demo_script.md`](../../artifacts/demo_script.md): the demo plan
