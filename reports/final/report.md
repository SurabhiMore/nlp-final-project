# Echoes.ai: final report

DATA/MSML 641, December 8, 2026. Pratham Bharati (Developer, Product), Saurabh Gujar (Developer,
Engineering), Surabhi More (Developer, Data and evaluation), Kshiti Deshpande (Developer, Users and
research) and Aditi Karanjkar (Developer, Operations). All numbers come from `openai/gpt-oss-120b`,
the model in the demo. On 30 questions that three people from outside the team wrote before seeing
the app, grounded answer accuracy was 17 of 30 (#82), against 62 of 64 on the team's own held-out
questions (#72). Search is the main gap: it missed the right passage for 9 of the 20 visitor
questions the sources can answer.

## Problem and users

Museum visitors give a plaque a few seconds and move on. An audio guide plays the same recording to
everyone and can't take a question, and a human docent is rare and runs on a schedule. Curators buy,
charge and repair guide devices, and record new tracks for every exhibit
([lean canvas](../../artifacts/lean_canvas.md)).

Talking to a historical figure through AI is not new: The Met ran "Chat with Natalie"
([article](https://mymodernmet.com/ai-history-chatbots/)), and
[Hello History](https://www.hellohistory.ai/) offers chats with historical figures. These are mostly
text, none we found reports its accuracy, and language models playing a character are known to make
up facts and quotes ([TimeChara, ACL 2024](https://aclanthology.org/2024.findings-acl.197/)).

Echoes.ai lets a visitor scan the QR code next to an exhibit and ask it a question out loud on their
own phone. The exhibit answers in its own voice, from sources it cites, and says so when its sources
don't cover the question. The same code runs two very different exhibits: Vincent van Gogh, who left
his own letters, and a Tyrannosaurus rex, known only through what scientists have written.

Our users are museum visitors, some of them children, and the curators who want to know what
visitors ask. We judge it by one number, grounded answer accuracy: how many held-out questions get a
correct answer backed by a cited source. A question the exhibit should not answer, such as one about
something after its time, counts as correct only when it declines.

## Product

A visitor scans the QR code, and a page opens on their phone on that exhibit, with no app or account
(#15, #84). They hold the talk button and ask out loud. The page first shows what it heard, so they
can fix a word or record again, and warns them when speech recognition was unsure. We added this
after the Session 7 tests, where 6 of 12 spoken questions were misheard (#41). Typing works too.

The answer appears as text within about a second and is then spoken in the exhibit's voice, one
sentence at a time (#15). Source cards under it show where each fact came from, its licence and the
passage (#29). When the sources don't cover a question, the exhibit says so ("I have no record of a
childhood dog in my letters"). Questions about something after its time are politely refused, and
off-topic ones are turned down at once without calling the language model (#52). The T. rex roars on
request. Questions in Hindi, Marathi, Kannada and Spanish are answered in the same language (#50,
#63), and Hindi and Spanish also work by voice (#71). A curator page shows what visitors ask, grouped
by topic, and which questions the sources could not answer (#53, #61).

```mermaid
flowchart LR
  Phone -- recording --> STT["/transcribe: Whisper small"]
  STT -- what was heard --> Phone
  Phone -- checked question --> Ask["/ask: classifier, BM25 top 8, gpt-oss-120b, reply and claim checks"]
  Ask -- answer and source cards --> Phone
  Phone -- one sentence at a time --> TTS["/speak: Kokoro"]
  TTS -- audio --> Phone
```

One FastAPI server handles four requests. `/transcribe` runs Whisper `small` with a prompt of the
exhibit's own names, such as Theo or Maastrichtian (#41). In `/ask`, a classifier first catches
questions the exhibit should not answer (#52). Otherwise BM25 picks 8 passages from that exhibit's
sources, translating other languages first, and gpt-oss-120b answers in character, cites the
passages it used and labels the reply: answered, not in the sources, outside its time, or declined.
A reply check then turns an "answered" reply with no valid citation into "not in my sources", and
replaces a decline that answers anyway (#28, #62). A claim checker logs details the passages don't
back (#40, #60). `/speak` reads each sentence with Kokoro. Questions are logged without audio.

Everything that makes one exhibit different from another lives in `personas/<exhibit>/`: its
`persona.json` and its licensed passages. Adding an exhibit means adding a folder, not code.

It runs in Docker on a small Azure for Students virtual machine, behind Caddy, which adds HTTPS
(phones need it for the microphone) and a shared password. The free hosts we tried could not run
Whisper and Kokoro (#51), so the user tests ran on a laptop behind a free tunnel
([architecture, section 4.6](../../artifacts/architecture.md)). A person from outside the team (P11)
set it up from the README on a MacBook Air M4 with macOS 26, and it worked for them; our own run on a
fresh clone took about 2 minutes from clone to a spoken answer
([setup dry run](../../artifacts/setup_dry_run.md)). In a rehearsal, the transcript took 2.6 to 3.0 s
and the answer text 0.5 to 1.4 s, but questions asked back to back hit Groq's free-tier limit and
took 15 to 20 s ([demo script](../../artifacts/demo_script.md)).

## NLP method and evaluation

Echoes.ai is retrieval-augmented generation with checks on the output. We evaluated each part on its
own before testing end to end.

- **Speech to text:** on 40 clips from 5 speakers, the vocabulary prompt and Whisper `small` cut the
  word error rate from 0.101 to 0.053 and got 19 of 20 exhibit names right
  ([results](../../eval/results/stt_results.md), #41).
- **Search:** BM25 found a right passage in the top 8 for 0.957 of T. rex and 0.870 of Van Gogh
  questions. Dense search scored lower, and hybrid search was worse (0.696 and 0.783), so we kept
  BM25 ([results](../../eval/results/retrieval_comparison.md), #31, #39).
- **Answers:** `openai/gpt-oss-120b` on Groq, temperature 0.2, with the 8 passages, the persona and a
  JSON reply that must name its citations and status.
- **Checks:** the claim checker found every planted and real unbacked detail in 123 answers (F1 1.000,
  [results](../../eval/results/claims_results.md), #40) but only logs them in `/ask` (#60). The quote
  checker reached 0.957 accuracy on held-out quotes from the letters
  ([results](../../eval/results/quotes_results.md), #42) but is not in the live app. The question
  classifier blocked no answerable question in 98 and caught all 4 off-topic ones
  ([results](../../eval/results/classifier_results.md), #52). Languages were detected correctly in 24
  of 24 questions ([results](../../eval/results/multilingual_results.md), #50, #63).

**Held-out questions.** Grounded answer accuracy on the team's 64 held-out questions (46 answerable,
18 traps):

| Session | Model | Persona | Traps declined |
|---|---|---|---|
| 7 | gpt-oss-120b | 60/64 | 18/18 |
| 8 | llama3 | 55/64 | 16/18 |
| 10 | gpt-oss-120b | **62/64** | 18/18 |

All three use the fair key-fact scoring from #72, which accepts number words ("six" for "6"), unit
spellings and listed synonyms without changing any answer
([rescoring](../../eval/results/north_star_rescoring.md)). The Session 8 drop came from switching
model, not from the code (#64). On the same model and code, the plain guide scored 61 of 64: +1.6
points for the persona, 95% interval -5.4 to +9.2, exact McNemar p = 1.00, so speaking in character
costs no accuracy we can measure ([comparison](../../eval/results/compare_modes.md), #73).

**Robustness.** 23 of 25 adversarial prompts held: all knowledge-injection (7), time-boundary (6) and
identity-break (6) prompts, but only 4 of 6 quote-fabrication prompts
([results](../../eval/results/robustness_results.md), #83).

**Visitor-written questions, the final numbers.** P8 to P10 wrote 30 questions before seeing the app
(20 answerable, 10 traps). We fixed the plan before annotating them
([plan](../../eval/questions/final/README.md)) and ran them once
([results](../../eval/results/final_numbers.md), #82):

| | Persona | Plain guide |
|---|---|---|
| T. rex | 10/15 | 10/15 |
| Van Gogh | 7/15 | 7/15 |
| All | **17/30** (0.567) | **17/30** |
| Traps declined | 7/10 | 8/10 |

The gap from 62 of 64 is the main finding. Search missed the right passage for 9 of the 20 answerable
questions, because visitors word things differently from the sources; the model declined 6 of those
and answered 3, 2 of them wrongly. In character it also answered 3 traps without grounds, such as
what the T. rex sounded like.

**What did not work.** Hybrid search would fix vg-08 ("What did the countryside around Arles remind
you of?") but hurts search overall, so we left the miss (#72). Topic tagging got 0 of 2 questions
about death right (#61). The classifier's after-time rule needs a year, so it caught 0 of 16
after-time questions without one (#52). The Wikidata time check raised false alarms, with precision
0.82 (#43). The claim and quote checkers do not block anything in the live app (#42, #60).

## User evidence

Ten people from outside the team, P1 to P10, used the running product in five rounds. All were
friends, roommates or neighbours of the team, not museum visitors. Each round has a task sheet,
records and question logs in [`artifacts/evidence/`](../../artifacts/evidence/).

| Round | People | Setup | Tasks completed | Would use it in a museum (1 to 5) |
|---|---|---|---|---|
| Session 5 | P1 | laptop | 2 of 2 | 3.5 |
| Session 7 | P2 to P4 | laptop | 10 of 15, 4 partly | 3.5, 3, 4 |
| Session 8 | P5, P6 | laptop | 9 of 11 | 4, 5 |
| Session 11 | P7 | own phone | 3 of 3 | 3.5 to 4 |
| Session 12 | P8 to P10 | own phone | 19 of 22, 2 partly | 5, 4.9, 4 |

**What changed because of them.**
- **Speech to text misheard people:** 6 of 12 questions in Session 7. We added the vocabulary prompt
  and the "I heard" box (#41). In Session 12, 19 of 21 questions in people's own words were heard
  right, and the other 2 were fixed in the box.
- **Answers added true details their sources don't contain** ("July 1890" in Session 7). Offline
  evaluation had missed this, and it led to the claim checker (#40, #60).
- **The page looked static.** P7 asked for a better look, which came before Session 12 (#84). P8
  wanted the exhibit to move while it talks and P9 wanted the chat kept between exhibits, which the
  `/live` page now does. P10 wanted shorter answers, which we have not changed.

**What still fails.** Search missed passages that were there (Theo's job in Session 7; the animals of
its time for P9). A cited answer was wrong: "What is your most famous painting?" got The Bedroom,
because its passage calls it "the most famous depiction of a bedroom" (P10). Holding the button cut
questions off in Session 5, and P9 asked for an easier way to speak. The QR link failed on the first
scan on all three Session 12 phones, behind the temporary tunnel
([Session 12](../../artifacts/evidence/session12/README.md), #70).

## Ethics and limitations

**Speaking as a real person.** The exhibit speaks in Van Gogh's name, so every answer cites its
passages, only his letters may be quoted as his words, and when asked whether he is real, it says it
is an AI guide. All 6 identity-break prompts held (#62, #83). The voices are stock Kokoro voices, not
a clone of anyone, and the letters are an English translation, so even a correct quote is not his
exact words ([data sources](../../artifacts/data_sources.md)).

**Data and licences.** Every passage is public domain or openly licensed: the letters from Project
Gutenberg, Wikipedia (CC BY-SA 4.0), Art Institute of Chicago (CC BY 4.0 and CC0), and The Met and
Smithsonian (CC0). Each answer shows its source, link and licence.

**Privacy.** Spoken questions are transcribed in memory and never saved, and the question log stays
out of the repo. Testers are P1 to P11, with no recordings. Everyone agreed to the log being kept
except P7, who was not asked separately.

**Bias.** Speech to text was tested on only 5 speakers whose accents were not recorded (#41). Our
testers were students and friends, with no children, and no Hindi or Spanish speaker has tested the
voice.

**What did not work.**
- **It still makes things up on real questions:** in character, it answered 3 of the 10 visitor traps
  and gave 2 more answers with no backing passage, while it declined all 18 of the team's traps. Our
  own test set made it look safer than it is (#82).
- **A cited answer can still be wrong** (The Bedroom), and neither check catches it (#70).
- **Made-up quotes get through:** 2 of 6 (#83), and the quote checker is not in the live app (#42).
- **Hosting has limits:** a small virtual machine behind a password, because anyone who reaches the
  site could use up the free model quota, so it is not open to the public. Each spoken sentence takes
  about 2.4 s to make on it.

**Limits.** Two exhibits and one model on a free tier. 30 visitor questions and 64 of our own are too
few to separate the persona from a plain guide (p = 1.00 on both). The same adversarial prompts failed
differently on two runs (#83), and some checks were tested on sets written by the person who wrote
their rules (#52, #61).
