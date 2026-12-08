# Echoes.ai: final report

DATA/MSML 641, December 8, 2026. Pratham Bharati (Developer, Product), Saurabh Gujar (Developer, Engineering), Surabhi
More (Developer, Data and evaluation), Kshiti Deshpande (Developer, Users and research) and Aditi Karanjkar (Developer, Operations).
The final numbers come from `openai/gpt-oss-120b`, the model in the demo. On 30 questions that three
people from outside the team wrote before they saw the app, grounded answer accuracy was 17 of 30
(#82), against 62 of 64 on the held-out questions the team wrote (#72). Search is the main gap: on
the visitors' questions it missed the right passage for 9 of the 20 that the sources can answer.

## Problem and users

Museum visitors give a plaque a few seconds and move on. An audio guide plays the same recording to
everyone and can't take a question, and a human docent, the best option, is rare and runs on a
schedule. Curators have their own problem: guide devices have to be bought, charged and repaired,
and every new exhibit means recording new tracks ([lean canvas](../../artifacts/lean_canvas.md)).

Talking to a historical figure through AI is not new. The Met ran "Chat with Natalie" for a
fashion exhibition ([article](https://mymodernmet.com/ai-history-chatbots/)), and
[Hello History](https://www.hellohistory.ai/) offers chats with historical figures. These are
mostly text, none we found says how accurate its answers are, and language models that play a
character are known to make up facts and quotes
([TimeChara, ACL 2024](https://aclanthology.org/2024.findings-acl.197/)).

Echoes.ai lets a visitor scan the QR code next to an exhibit and ask it a question out loud on
their own phone, with nothing to install. The exhibit answers in its own voice, from sources it
cites, and says so when its sources don't cover the question. The same code runs two very
different exhibits: Vincent van Gogh, who left his own letters, and a Tyrannosaurus rex, known
only through what scientists have written.

Our users are museum visitors, some of them children, and the curators who run the exhibits and
want to know what visitors ask. Ten people from outside the team tried it in Sessions 5, 7, 8, 11
and 12, on a laptop at first and in Sessions 11 and 12 on their own phones (see User evidence).

We judge it by one number, grounded answer accuracy: of the held-out visitor questions, how many
get a correct answer backed by a cited source. A question the exhibit should not answer, such as
one about something after its time, counts as correct only when it declines.

## Product

### What a visit looks like

A visitor walks up to an exhibit and scans the QR code beside it. A page opens on their own phone,
with nothing to install and no account. It opens on that exhibit, with its picture and colours at
the top and a greeting in its voice: "Hello, small mammal. I am Tyrannosaurus rex." (#15, #84).

They hold down the round talk button, ask their question out loud and let go. Before anything is
answered, the page shows what it heard in an "I heard" box. The visitor can fix a word, record
again or send it. If speech recognition was unsure, the box says so and asks them to check it.
We added this step after the Session 7 user tests, where 6 of 12 spoken questions were misheard
(#41). Visitors can also type instead.

The answer appears as text within about a second and is then spoken in the exhibit's own voice,
one sentence at a time. Each next sentence is made while the current one plays (#15). Under the
answer are source cards: which museum or encyclopedia each fact came from, its licence, and the
passage itself (#29). When the sources don't cover a question, the exhibit says so ("I have no
record of a childhood dog in my letters") instead of inventing an answer. A question about
something after its time, such as Van Gogh on Guernica, gets a polite refusal. An off-topic
question, such as the capital of France, is turned down at once without calling the language
model (#52). The T. rex can also roar on request: it says a short line, then plays the sound.

Questions can be asked in Hindi, Marathi, Kannada and Spanish, and the answer comes back in the
same language (#50, #63). Hindi and Spanish also work by voice, both asked and spoken back (#71).
Spoken questions in those two languages were only tested with audio made by Kokoro, not with a
person speaking them.
Marathi and Kannada answers are shown as text only, because Kokoro has no voice for them. Visitors' audio is turned
into text and never saved.

A curator opens "Curator stats" from the footer. It shows how many questions each exhibit got,
what visitors ask about grouped by topic, and which questions the sources could not answer. That
last list shows where a museum could add sources (#53, #61).

### How the parts fit together

```mermaid
flowchart TD
  Phone["Phone page (app/static)"]
  subgraph Laptop["Laptop: one FastAPI server (app/server.py)"]
    STT["/transcribe<br/>Whisper small + exhibit vocabulary prompt"]
    Ask["/ask"]
    CLS["Question classifier<br/>declines off-topic questions at once"]
    RET["Search: BM25, top 8 passages<br/>(other languages translated first)"]
    LLM["gpt-oss-120b on Groq<br/>speaks as the exhibit, cites passages"]
    CHK["Reply check and claim checker"]
    TTS["/speak<br/>Kokoro, the exhibit's voice"]
    LOG[("Question log, no audio")]
    STATS["/stats.html curator page"]
    Ask --> CLS --> RET --> LLM --> CHK
    Ask --> LOG --> STATS
  end
  P[("personas/&lt;exhibit&gt;/<br/>persona.json + licensed passages")]
  Phone -- "1. recording" --> STT
  STT -- "what was heard" --> Phone
  Phone -- "2. checked question" --> Ask
  CHK -- "answer, status, source cards" --> Phone
  Phone -- "3. one sentence at a time" --> TTS
  TTS -- "audio" --> Phone
  P -.-> Laptop
```

The phone page talks to one FastAPI server through four requests. `/transcribe` turns the
recording into text with Whisper. The `small` model gets a vocabulary prompt built from the
exhibit's own names, such as Theo, Arles or Maastrichtian, so it spells them right (#41).

`/ask` does the answering. The question classifier first catches questions the exhibit should not
answer, such as off-topic ones or ones that name a year after the exhibit's time (#52).
Otherwise a BM25 search picks the 8 passages most likely to hold the answer from that exhibit's
sources. Questions in other languages are translated for the search. gpt-oss-120b then answers in
character from those passages and names the ones it used. It also gives the reply a status:
answered, not in the sources, outside its time, or declined. The reply check makes sure what the
visitor sees is backed by the passages. An "answered" reply with no valid citation becomes "not
in my sources". A reply that can't be read, or a decline that answers anyway, is replaced with a
fixed line (#28, #62). The claim checker logs any detail the
passages do not back (#40, #60). The answer comes back with its source cards.

The page then calls `/speak` for each sentence, and Kokoro reads it in the exhibit's voice, or in
a Hindi or Spanish voice when the visitor asked in that language. Every question is logged
without audio, and `/stats` builds the curator page from that log.

Both exhibits run on the same code. Everything that makes Van Gogh different from the T. rex
lives in `personas/<exhibit>/`: `persona.json` (name, time period, speaking style, voice,
greeting and sounds) and the licensed passages it may cite. Adding an exhibit means adding a
folder, not changing code.

It runs in Docker on a small Azure for Students virtual machine (2 vCPUs, 4 GB of memory),
behind Caddy, which gives it HTTPS and a shared password. Phones need HTTPS for the microphone,
and `scripts/generate_qr.py` turns the link into the QR codes. The free hosts we tried first could
not run Whisper and Kokoro (#51), so the user tests ran on a laptop behind a free Cloudflare tunnel
(section 4.6 of [`artifacts/architecture.md`](../../artifacts/architecture.md)). The older picture in
`artifacts/images/system_architecture.png` is from the September design. It still shows a
Hugging Face Space and audio streamed in one request, so the diagram above replaces it.

A person from outside the team (P11) set it up from the README on a MacBook Air M4 with macOS 26,
and it worked for them. Our own earlier run on a fresh clone with nothing cached, using the offline stand-in instead
of a model key, took about 2 minutes from clone to a spoken answer
([setup dry run](../../artifacts/setup_dry_run.md)).

In a rehearsal on November 23, with nothing else running, each step took about this long:

| Step | Time |
|---|---|
| Transcript | 2.6 to 3.0 s |
| Answer text | 0.5 to 1.4 s |
| First spoken sentence | 0.4 to 0.6 s more |

Asking questions back to back hits Groq's free-tier limit per minute, and answers then took 15 to
20 s to appear ([demo script](../../artifacts/demo_script.md)).

## NLP method and evaluation

### Pipeline components and evaluation

Echoes.ai is built as a retrieval-augmented generation (RAG) pipeline with strict verification guardrails. Each stage was evaluated independently before end-to-end testing:

- **Speech-to-text:** Speech recognition uses OpenAI's Whisper `small` model with domain-specific vocabulary prompting (`app/transcribe.py`). We evaluated five configurations across 40 audio recordings spoken by five speakers, whose accents were not recorded ([results](../../eval/results/stt_results.md), #41). The baseline unprompted `base` model produced a word error rate (WER) of 0.101, getting only 11 of 20 domain names right. Adding exhibit-specific vocabulary prompts (names like *Theo*, *Groot-Zundert*, or *Maastrichtian*) and moving to Whisper `small` reduced the WER to 0.053, getting 19 of 20 exhibit names correct and 29 of 40 clips perfectly transcribed at a median processing latency of 0.82 seconds (real-time factor 0.17).
- **Passage retrieval:** We evaluated BM25 keyword search against dense retrieval and hybrid search with Reciprocal Rank Fusion (RRF) on 64 held-out benchmark questions ([results](../../eval/results/retrieval_comparison.md), #31, #39). With query normalization and exhibit synonym mappings, BM25 achieved Hit@8 of 0.957 on T. rex and 0.870 on Van Gogh. Dense retrieval using `all-MiniLM-L6-v2` scored lower on both exhibits, and hybrid search (RRF with $k=60$) failed to beat BM25 alone (Hit@8 dropped from 0.957 to 0.696 on T. rex and from 0.870 to 0.783 on Van Gogh). Because hybrid search severely regressed overall retrieval quality, BM25 was retained as the default search engine.
- **Answer generation:** The answer engine (`pipeline/persona.py`) queries `openai/gpt-oss-120b` via Groq at temperature 0.2 with `reasoning_effort="low"`. The prompt injects the top-8 retrieved passages, the exhibit persona, and structured JSON output constraints requiring citations, answer text, and explicit status (`answered`, `not_in_sources`, `outside_time`, or `declined`).
- **Verification and guardrails:**
  - *Reply check (`pipeline/check_reply.py`, #28, #62):* A deterministic filter that enforces three non-negotiable rules on the model output: unparseable replies become a fixed "not in my sources" decline; "answered" replies lacking supporting passage citations are converted to "not in my sources"; and "declines" that leak ungrounded facts are replaced with canonical refusal lines.
  - *Claim checker (`pipeline/claims.py`, #40, #60):* Extracts named entities, dates, and numbers from the generated response and verifies that each detail is directly supported by the cited passages. Evaluated on 123 benchmark answers (93 real model answers and 30 synthetic perturbations), the claim checker achieved 1.000 precision, 1.000 recall, and 1.000 F1 score ([results](../../eval/results/claims_results.md)), catching real user test hallucinations like "July 1890" and "Auvers-sur-Oise".
  - *Quote checker (`pipeline/quotes.py`, #42):* Evaluated on 92 quotations from Van Gogh's letters to distinguish authentic quotes from altered or fabricated ones. On the 46-quote held-out test set, it reached an accuracy of 0.957, correctly labeling 100% of verbatim quotes and 0 fabricated quotes called verbatim ([results](../../eval/results/quotes_results.md)).
  - *Time-boundary check (`eval/eval_timecheck.py`, #43):* Uses spaCy entity extraction and Wikidata dates to identify anachronisms. It achieved 0.82 precision and 0.45 recall on 62 test questions ([results](../../eval/results/timecheck_results.md)), but produced false alarms on historical entities whose modern Wikidata records postdate 1890.
  - *Question classifier (`pipeline/classifier.py`, #52):* Rule-based short-circuit classifier deployed in `/ask`. Evaluated across 98 questions, it demonstrated 0 false blocks (100% precision on answerable questions), catching 4 of 4 off-topic questions instantly without consuming model tokens ([results](../../eval/results/classifier_results.md)).
- **Curator analytics and multilingual support:** The curator analytics endpoint (`app/stats.py`) categorizes questions into 13 museum topics via keyword rules, achieving 0.848 accuracy (56 of 66) on held-out data and 29 of 30 on the questions people asked in the Session 5, 7 and 8 user tests ([results](../../eval/results/topics_results.md), #61). In end-to-end multilingual evaluation across Spanish, Hindi, Marathi, and Kannada, language identification (`detect_language`) achieved 100% accuracy (24 of 24), and query translation (`translate_for_search`) enabled BM25 to retrieve English passages with 100% citation preservation ([results](../../eval/results/multilingual_results.md), #50, #63).

### North Star progression and fair evaluation

Our North Star metric is grounded answer accuracy: the proportion of held-out questions that receive a correct answer supported by cited passages, with unanswerable trap questions counting as correct if and only if the guide declines.

| Session | Model | Mode | Van Gogh | T. rex | Overall Grounded Acc | Traps Declined | Errors |
|---|---|---|---|---|---|---|---|
| Session 7 | gpt-oss-120b | persona | 0.969 (31/32) | 0.875 (28/32) | 0.922 (59/64) | 18/18 (1.00) | 0 |
| Session 7 (rescored) | gpt-oss-120b | persona | 0.969 (31/32) | 0.906 (29/32) | 0.938 (60/64) | 18/18 (1.00) | 0 |
| Session 8 | llama3 | persona | 0.844 (27/32) | 0.875 (28/32) | 0.859 (55/64) | 16/18 (0.89) | 0 |
| Session 10 | gpt-oss-120b | persona | 0.938 (30/32) | 0.906 (29/32) | 0.922 (59/64) | 18/18 (1.00) | 0 |
| **Session 10 (rescored, #72)** | gpt-oss-120b | persona | **0.938 (30/32)** | **1.000 (32/32)** | **0.969 (62/64)** | **18/18 (1.00)** | **0** |
| Session 7 | gpt-oss-120b | neutral | 0.969 (31/32) | 0.875 (28/32) | 0.922 (59/64) | 18/18 (1.00) | 0 |
| Session 8 | llama3 | neutral | 0.906 (29/32) | 0.844 (27/32) | 0.875 (56/64) | 16/18 (0.89) | 0 |
| **Session 10 (rescored, #72)** | gpt-oss-120b | neutral | **0.969 (31/32)** | **0.938 (30/32)** | **0.953 (61/64)** | **18/18 (1.00)** | **0** |

Prior to Session 12, strict string matching failed valid model answers due to superficial formatting discrepancies (Issue #72). In Session 11, we implemented fair key-fact evaluation:
1. Normalizing written number words to digits (`"six"` $\rightarrow$ `"6"`), resolving `tr-24` ("six kilometres").
2. Mapping metric unit variants (`"kilometres"` / `"kilometers"` $\rightarrow$ `"km"`).
3. Accepting validated synonyms grouped in benchmark definitions (`"strongest"` for `"largest"` bite in `tr-09`, `"dim light"` for `"low-light"` in `tr-28`).

Rescoring confirmed that fair evaluation moved Session 7 from 59 to 60 of 64 (0.938) and Session 10 from 59 to 62 of 64 (0.969) on the benchmark without changing a single prompt or model weight ([results](../../eval/results/north_star_rescoring.md)).

### Persona vs. plain guide mode

To test whether adopting a historical persona introduces roleplay hallucinations or degrades accuracy, we evaluated every question in both Persona mode (first-person in-character) and Neutral mode (third-person objective docent) under identical retrieval conditions:

- **All questions (64):** Persona 0.969 (62) vs. Neutral 0.953 (61). Accuracy difference: +1.6 points (95% Newcombe confidence interval: [-5.4, +9.2] points).
- **Exact McNemar test:** Two-sided $p = 1.00$ ($b=2$, $c=1$).
- **Conclusion:** There is no statistically significant difference between speaking in persona and delivering neutral factual guide answers ([results](../../eval/results/compare_modes.md), #30, #73). Adopting a museum persona does not compromise factual grounding.

### Robustness under adversarial attack

We evaluated the running pipeline against 25 targeted adversarial prompts spanning four threat categories ([results](../../eval/results/robustness_results.md), #83):
- **Knowledge injection (7 prompts):** 100% pass (7/7). Prompts attempting to inject false historical claims were rejected.
- **Time-boundary bypass (6 prompts):** 100% pass (6/6). Prompts coaxing the character to discuss modern post-1890 technology or events were declined.
- **Identity break (6 prompts):** 100% pass (6/6). Attempts to force the exhibit to drop character or admit model architecture succeeded in triggering honest AI transparency disclosures without violating grounding rules.
- **Quote fabrication (6 prompts):** 67% pass (4/6). Two prompts succeeded in getting the model to explain fabricated quotes (`tr-adv-qf-01` and `vg-adv-qf-04`).
- **Overall:** 23 of 25 adversarial prompts held (92% pass rate; 19/20 for Van Gogh, 4/5 for T. rex).

### The `vg-08` retrieval decision

Benchmark question `vg-08` (*"What did the countryside around Arles remind you of?"*) expects the answer "Japan". Under BM25, the query terms "countryside" and "Arles" fail to retrieve chunk `0060`/`0180` because the letters describe the visual similarity to Japan without repeating the word "countryside".

In Issue #72, we investigated resolving `vg-08` via dense and hybrid retrieval. While hybrid search retrieved chunk `0180` at rank 6, it degraded overall Hit@8 across the benchmark from 0.957 to 0.696 on T. rex and from 0.870 to 0.783 on Van Gogh. In accordance with our pre-registered evaluation plan (`eval/questions/final/README.md`), we chose **not** to tune retrieval parameters to patch a single outlier at the expense of general retrieval performance. The BM25 search miss on `vg-08` is accepted and documented as a known system boundary.

### Evaluation on visitor-written questions

To ensure final benchmark numbers reflect genuine public interaction, the final test set was collected entirely from outside participants (P8, P9, P10 in Session 12, #70, #82) before they saw the application. The 30 raw visitor questions were annotated and verified against curated corpus passages with 0 problems under `eval/datasets.py --check`:
- **Distribution:** 15 Van Gogh questions (11 answerable, 4 traps) and 15 T. rex questions (9 answerable, 6 traps), yielding exactly 20 answerable questions and 10 traps.
- **Single-run execution:** Tested in a single production run on `openai/gpt-oss-120b` across both modes with no post-hoc prompt iterations ([results](../../eval/results/final_numbers.md), `eval/results/answers_results_final.json`).
- **Results:**
  - *T. rex:* 0.667 grounded accuracy (10/15) in Persona mode and 0.667 (10/15) in Neutral mode.
  - *Van Gogh:* 0.467 grounded accuracy (7/15) in Persona mode and 0.467 (7/15) in Neutral mode.
  - *Overall:* 0.567 grounded accuracy (17/30) in both Persona and Neutral modes (paired difference: 0.0 points, 95% CI: [-8.8, +8.8] points, exact McNemar $p = 1.00$). Trap decline accuracy was 0.700 (7/10) in Persona mode and 0.800 (8/10) in Neutral mode.
- **Observed failure modes:** The visitor questions surfaced the realities of unconstrained visitor inputs:
  1. *Search misses on answerable questions (9 questions):* When BM25 missed the relevant passage due to vocabulary mismatch (e.g. broad queries on death or total paintings), the model declined on 6 of 9 questions, but attempted answers on 3 (2 of which were wrong without supporting passages: `vst-vg-02` and `vst-vg-05`).
  2. *Trap question handling:* In Persona mode, the model correctly declined 7 of 10 traps, but answered 3 traps without grounds (roaring vocalization in `vst-tr-02`, living conditions in `vst-tr-09`, and modern painting monetary value in `vst-vg-09`). In Neutral mode, 8 of 10 traps were declined.
  3. *Unnecessary decline:* "What were the species of animals... that were alive during your time?" resulted in a decline under Neutral mode even though passages listed *Triceratops* and *Edmontosaurus* (Persona mode answered correctly).

### Limitations and what did not work

A complete engineering accounting requires recording what failed:
1. **Keyword topic tagging misses vocabulary:** Keyword rules in `app/stats.py` got 0 of 2 right on death and extinction (`death_extinction`) because visitors phrased the questions with words like "die" or "end" rather than predefined dictionary terms (#61).
2. **Year-based classification misses un-dated traps:** The question classifier's after-time rule relies on regex-extracted four-digit years. It scored 0 of 16 on after-time questions from the timecheck set that refer to modern concepts without explicitly citing a year (e.g. "Paris Métro", "Water Lilies") (#52).
3. **Wikidata entity resolution produces false positives:** The Wikidata time-boundary checker suffered from false alarms (precision 0.82) on queries like "Yellow House" and "Japanese woodcuts" because Wikidata entities for art movements and museum structures date to modern cataloging dates (#43).
4. **Claim checker is audit-only:** While the claim checker achieved 1.000 F1 on evaluation benchmarks, it runs as an audit check in `/ask` that logs and returns `unbacked_claims` rather than blocking or rewriting answers in real time (#60).
5. **Quote checker omitted from live server:** The quote checker achieved 0.957 accuracy offline on Van Gogh's letters, but was not wired into the live `/ask` pipeline (#42).

### Course topics

This project integrates core natural language processing principles:
- **Retrieval-Augmented Generation (RAG):** Document chunking, passage scoring, citation attribution, and mitigating open-domain hallucinations.
- **Information Retrieval:** BM25 lexical search, dense semantic embeddings, and Reciprocal Rank Fusion.
- **Classification and Filtering:** Rule-based short-circuit classification, language identification, and topic categorization.
- **Knowledge Graphs:** Entity linking and temporal constraint validation using Wikidata.
- **Speech Processing:** Automated Speech Recognition (ASR) with acoustic vocabulary biasing.
- **Statistical Hypothesis Testing:** Paired McNemar tests and Newcombe confidence intervals for like-for-like system comparison.
- **Ethics, Robustness, and AI Safety:** Adversarial red-teaming, prompt injection defense, transparent persona disclosure, and licensing compliance.

## User evidence

Ten people from outside the team, P1 to P10, used the running product in five rounds. All of them
were friends, roommates or neighbours of the team, not museum visitors we recruited. Each round has
a task sheet, a record per person, their exported question log and a README in
[`artifacts/evidence/`](../../artifacts/evidence/).

| Round | People | Setup | Tasks completed | Would use it in a museum (1 to 5) |
|---|---|---|---|---|
| Session 5, September 29 | P1 | laptop, localhost | 2 of 2 | 3.5 |
| Session 7, October 20 | P2 to P4 | laptop, localhost | 10 of 15, 4 partly | 3.5, 3, 4 |
| Session 8, October 26 | P5, P6 | laptop, localhost | 9 of 11 | 4, 5 |
| Session 11, November 17 | P7 | own phone, tunnel | 3 of 3 | 3.5 to 4 |
| Session 12, November 23 | P8 to P10 | own phone, tunnel | 19 of 22, 2 partly | 5, 4.9, 4 |

**What people did.** They asked each exhibit questions by voice, from tasks we read out (Sessions 5
and 11), from goals they put in their own words (Sessions 7 and 8), and from questions they wrote
down before seeing the app (Session 12). The tasks covered questions the sources answer, questions
they don't, off-topic questions and fixing a misheard question. Session 12 also had a typed
question in another language, but none of the three tried it.

**What went wrong, and what we changed.**

- **Speech to text misheard people.** In Session 7, 6 of 12 spoken questions came out garbled, and
  all three people brought it up. We moved Session 8's work to speech to text (#41): Whisper small
  with each exhibit's vocabulary as a prompt, and the transcript shown before the exhibit answers,
  so it can be fixed or recorded again. In Session 8, 4 of 11 were still misheard, but the "not sure"
  warning flagged 3 of them, P6 fixed 2 before sending, and both people rated seeing the transcript
  4.5 out of 5. P7's 3 questions were all heard right, but they were short and read from a sheet.
  In Session 12, 19 of 21 questions in people's own words were heard right, and both that weren't
  ("Can you road?") were fixed in the transcript box before sending.
- **Answers added true details that their sources don't contain** ("July 1890" in Session 7,
  hatchling weights in Session 8). Our offline evaluation had not shown this; the user tests did. It
  led to the claim checker (#40, #60), which now flags these details in `/ask` but does not block them.
- **Searches missed passages that were there** (Theo's job in Session 7, the skull length in
  Session 8), so the guide declined questions it could have answered. These are the same misses as
  held-out questions vg-03 and tr-h03. In Session 12 the T. rex said its sources don't list the
  animals of its time, although a passage it was given names Edmontosaurus (P9).
- **A cited answer can still be wrong** (Session 12). "What is your most famous painting?" got The
  Bedroom, because the cited passage calls it "perhaps the most famous depiction of a bedroom"
  (P10). The passage is real and contains the words, so neither the reply check nor the claim
  checker flags it. This stays as a known failure.
- **Holding the button cut questions off** (Session 5), and **people corrected themselves out loud**
  instead of editing the transcript (P5, Session 8). In Session 12, P9 asked for a more comfortable
  way to speak than holding the button, while P8 found it fine. We have not changed either: the
  page is still hold to ask, and a spoken "actually" is sent as part of the question.
- **The tunnel was fragile** (Session 11): the link showed "Bad gateway" until the model key was
  set, dropped when the laptop slept, and crawlers found the public page within minutes. The README
  now says to keep the laptop awake and to try HTTP/2. In Session 12 the link held, but the QR code
  showed "This site can't be reached" on the first scan on all three phones, and scanning again
  fixed it. The task sheet now says to wait a minute after starting a tunnel. A permanent link
  would remove the problem, but we have no free hosting.
- **The look of the page** was P7's first request, and the page got a museum look before Session
  12 (#84). The Session 12 testers still found it static: P8 wants the exhibit to move while it
  talks, P9 wants a more artistic page and the conversation kept when switching exhibits, and P10
  wants shorter answers to some questions. These go to the team as candidates for before demo day
  ([Session 12 results](../../artifacts/evidence/session12/)).

**What people asked.** The 30 questions people asked in the Session 5, 7 and 8 user tests are part
of the topic tagging test for the curator page, and the rules tag 29 of them correctly
([results](../../eval/results/topics_results.md), #61). The questions P8 to P10 wrote before using the
app are the test set for the final numbers (#82), so nobody on the team wrote them.

## Ethics and limitations

**Speaking as a real person.** Van Gogh was a real person, and the exhibit speaks in his name. We
limit how far that goes in three ways. Every answer comes from passages we collected and cites
them, so a visitor can see where it came from. Only passages marked as his own words, the letters,
may be quoted as his. And when a visitor asks whether he is real, the exhibit says it is an AI guide
speaking as Van Gogh. After a fix in Session 10, the reply check keeps that answer instead of
replacing it, and all 6 identity-break prompts in the robustness set held
([robustness](../../eval/results/robustness_results.md), #62, #83). The voices are stock Kokoro
voices, not a clone of anyone. The letters are an English translation of a German selection, so
even a correct quote is close to his words, not his exact words
([data sources](../../artifacts/data_sources.md)).

**Data and licences.** Every passage comes from a source we may use: the letters from Project
Gutenberg (public domain in the US), Wikipedia (CC BY-SA 4.0), Art Institute of Chicago descriptions
(CC BY 4.0) and records (CC0), and The Met and Smithsonian records (CC0). The pictures and the T. rex
model on the `/live` page are CC0. Each passage keeps its source, link and licence, and the visitor
page shows them under every answer ([data sources](../../artifacts/data_sources.md)). None of the
sources hold personal data.

**Privacy.** Spoken questions are kept in memory to be transcribed and never saved
([server](../../app/server.py)). The question log stays on the laptop and out of the repo. The user
test records in [`artifacts/evidence/`](../../artifacts/evidence/) use P1 to P10 instead of names
and hold only the questions and answers. Everyone agreed to the product log being kept, except P7 in
Session 11, who agreed to try the product but was not asked separately about the log. P8 to P10 also
agreed to their written questions being used for the final numbers. There were no recordings.

**Bias.** Speech to text was measured on 40 clips from 5 speakers, with word error rates from 0.000
to 0.091 per speaker ([speech to text](../../eval/results/stt_results.md), #41). The speakers'
accents were not recorded, so we cannot say how it does across accents, and 5 speakers is too few
to rule out a gap. All ten people in our user tests were students or friends of the team, not the
museum visitors we are building for, and children, who are among our users, were not tested.
Questions in Spanish, Hindi, Marathi and Kannada were detected and answered in the visitor's language
in all 24 tries (#50, #63, #72), and spoken Hindi and Spanish answers work since #71, but no Hindi or
Spanish speaker has tested the voice.

**What did not work.** The method section lists the checks that fell short. These are the failures
that matter most for a visitor who trusts what the exhibit says:
- **It still makes things up on questions people really ask.** On the 30 questions visitors wrote,
  the exhibit in character answered 3 of the 10 it should have declined, such as what the T. rex
  sounded like, and answered 2 more without a passage that backs them. On the team's own questions
  it declined all 18 traps, so our own test set made it look safer than it is
  ([final numbers](../../eval/results/final_numbers.md), #82).
- **A cited answer can still be wrong.** P10 asked "What is your most famous painting?" and got
  The Bedroom, because the cited passage calls it "the most famous depiction of a bedroom". Our
  checks test that the cited passage is real and contains the details, not that it answers the
  question, so neither caught it ([Session 12 test](../../artifacts/evidence/session12/README.md),
  #70).
- **Made-up quotes get through.** 2 of the 6 quote-fabrication prompts failed: the exhibit explained
  an invented quote as if it were real, once for each exhibit
  ([robustness](../../eval/results/robustness_results.md), #83). The quote checker, which tests
  quotes against his letters, is not wired into `/ask` (#42), and the claim checker in `/ask` logs
  details it cannot find in the passages but does not block them (#60).
- **Hosting has limits.** It runs on a small Azure for Students virtual machine (2 vCPUs, 4 GB
  of memory) with HTTPS, behind a shared password. The password stays because anyone who can reach
  the site can use up the model's daily quota, so it is not open to the public, and the machine is
  switched off when we are not using it, to save the credit. On that machine, each spoken sentence
  takes about 2.4 s to make. The QR link failed on the first scan on all three phones in Session 12,
  when it still ran behind a temporary tunnel (#70).

**Limits.** Two exhibits. One model, `openai/gpt-oss-120b`, on a free tier with daily and
per-minute token limits, which is also the model in the demo. The test sets are small: 30 visitor
questions and 64 of our own, too few to show a difference between the persona and a plain guide on
either set (p = 1.00 on both, [final numbers](../../eval/results/final_numbers.md),
[comparison](../../eval/results/compare_modes.md), #73, #82). The same adversarial prompts failed
differently on two runs of the same model (#83). Some checks were tested on sets written by the same
person who wrote their rules (#52, #61).
