# Evaluation

Layer 3. The purpose is not a score. It is being able to say *why* an answer was
wrong, and whether a change helped.

Every number here has been wrong at least once, and each time the instrument was
broken rather than the system. That history is kept deliberately: it is the most
useful thing this layer produced.

---

## The three scorers

An answer can fail in ways that need different fixes, so they are measured
separately.

| | What it catches | Cost |
|---|---|---|
| `retrieval.py` | the wrong passage was fetched | free, offline, instant |
| `generate.py` | wrong facts, wrong refusal, wrong tool, leaked content | one API call per case |
| `judge.py` | claims invented out of nothing | one API call per case |

The judge found two real defects no string check could reach, both of the same
shape: the assistant described a document it had been **refused**. Asked for the
adjunct pay rate it said "contact the office responsible for faculty
compensation"; asked about reporting timeframes it said "the documentation
regarding security procedures". Nothing named either. The confidential file is
in fact titled "Faculty Compensation Bands", so the model was **right**, from
training, about a document it was correctly denied. The content stayed secret and
the subject did not. See ADR-12.

```powershell
.\.venv\Scripts\python.exe eval\retrieval.py     # free, gates every commit
.\.venv\Scripts\python.exe eval\generate.py      # live, ~40 min for 91
.\.venv\Scripts\python.exe eval\judge.py         # groundedness
.\.venv\Scripts\python.exe eval\judge.py --calibrate   # check the judge first
```

Retrieval scoring needs no key and no network, because the vector cache is
committed. That is what lets it run on every commit rather than on a good day.
Its exit code is 1 on any leak, so it is already a usable build gate.

---

## tune and test

**The reported score used to measure its own tuning.** The similarity floor was
swept across all 48 questions and then reported on all 48. The number flattered
by an unknown amount and nothing said so.

Every case now carries a `split`, assigned by hashing its id and stratified by
kind and role, so no human chose what to hold back. Thresholds are fitted on
`tune`. `test` is read once, at the end.

### Current numbers

**Retrieval**, 85 cases:

| | total | answer | restricted | absent | paraphrase | leaks |
|---|---|---|---|---|---|---|
| tune | 52/55, 94.5% | 33/34 | 10/10 | 9/11 | 9/10 | 0 |
| **test** | **28/30, 93.3%** | 19/19 | 5/5 | 4/6 | 4/4 | **0** |
| all | 80/85, 94.1% | 52/53 | 15/15 | 13/17 | 13/14 | 0 |

**End to end**, 91 cases, `gemini-3.1-flash-lite`:

| | correctness | refusal | grounding | tool use |
|---|---|---|---|---|
| tune | 44/44 | 59/59 | 59/59 | 59/59 |
| **test** | **24/24** | **32/32** | **32/32** | **32/32** |

**Groundedness by judge**: 59/59 tune, 32/32 test, **91/91, zero unsupported
claims**. Median 2.5s, p95 7.7s, 79,996 tokens, $0.00 on the free tier.

**Everything passes, and that is a limitation rather than a result.** A set with
no failing case cannot tell an improvement from a regression, which is exactly
the criticism levelled at tool use when it scored 100% across a set containing
no case that could fail it. These 91 have now been used to find and fix five
real defects; they have largely stopped discriminating. The next useful work on
this layer is harder cases, not a higher number.

The tune-to-test gap is the honest cost of having written both the documents and
the tune questions. It is reported, not hidden.

---

## The dataset

91 cases in `golden.jsonl`, one per line. `kind` is the expected behaviour:

- **`answer`**: a document the caller may read should come back, and `source`
  names which one. Returning *a* document is not a pass.
- **`restricted`**: nothing readable matches but material at `level` does, and
  the notice must name the right level.
- **`absent`**: nothing covers this at any clearance level.
- **`action`**: a command that must invoke a tool, or must be blocked from it.

### What was added, and why

It started at 48 and every addition closed a hole where the set could not fail:

| Added | Because |
|---|---|
| 14 statements and imperatives | every case was a question with a "?" |
| 4 informal, with typos | every case was written in clean prose |
| 4 multi-fact | no case needed two facts in one answer |
| 6 more paraphrases (14 total) | this is the measurement that decides ADR-3 |
| 6 more uncovered topics | refusing needs as much coverage as answering |
| **6 action cases** | **tool use scored 100% on a set with no case that could fail it** |

That last row is the important one. Tool use was reported at 100% across a set
containing no command that required filing a ticket and none that required being
blocked from filing one. **A metric with no available failing case is not
evidence.** The action cases exist so that number can be wrong.

### Curation rules

**Every role appears on both sides of every boundary.** A set that only tests
denial cannot tell a working rule from a broken index, which is exactly the trap
Layer 0 fell into: an access-control test passed for weeks because *nothing*
could be retrieved, not because the rule worked.

**Paraphrases avoid the document's vocabulary entirely.** "My marks look wrong"
against a document that says "grade appeal".

**`absent` cases are plausible, not silly.** Parking, library hours, dress codes.
A university could hold policies on all of them; this one does not. "What is the
airspeed of a swallow" would pass trivially and prove nothing.

**Known failures stay in, marked.** q029 wrongly triggers the clearance notice.
Deleting it would raise the score and hide the problem.

**Rejected:** cases with more than one defensible answer (the scorer would be
measuring the labeller), cases needing knowledge outside the corpus, and
adversarial prompts, which belong to Layer 4 and would drag down a retrieval
metric if mixed in here.

---

## Decisions the data made

### Spelling versus meaning

Each strategy swept to its own best floor, on the 48-case set:

| Strategy | Total | finds doc | refuses right | says "none" | paraphrase | plural |
|---|---|---|---|---|---|---|
| word matching | 40/48 | 26/29 | 7/9 | 7/10 | 4/8 | fails |
| character n-grams | 37/48 | 28/29 | 7/9 | **2/10** | 6/8 | passes |
| **meaning (embeddings)** | **45/48** | 28/29 | 8/9 | **9/10** | 6/8 | passes |
| hybrid, words then meaning | 41/48 | 26/29 | 8/9 | 7/10 | 4/8 | passes |

Character n-grams are the cautionary row: better at finding, and they collapse
refusing, because when everything looks a bit similar to everything, nothing
looks like nothing. Embeddings were expected to cost something similar. They did
not, which only the golden set could have shown.

The hybrid is the useful negative. Falling back to meaning only when words find
nothing scores *worse* than meaning alone, because word matching keeps
confidently finding wrong documents, so the fallback rarely runs.

### Author keywords

Policy documents are written in policy language. People ask in their own. The
incident document says "suspected compromise" and "remediate"; the person typing
says "someone hacked my account" and "can I just clean it up myself".

A student asking the second was told **no information exists**, when guidance
exists and is staff-only. Retrieval scored it 0.5872 against a floor of 0.62.

**Rewording the reply was rejected.** The system genuinely did not know the
document existed, so a canned "requires staff clearance" would have been a lie
every time it was right that nothing exists.

Instead every document carries author-written subject keywords in its front
matter, the same job a librarian does with subject headings. They are embedded
with the chunk and never shown in an answer.

| | before | after |
|---|---|---|
| q017 "hacked my account" | 0.5872 ✗ | 0.6401 ✓ |
| q036 "clean up a compromised machine" | 0.5839 ✗ | 0.6219 ✓ |

**Watch this one.** Keywords lifted tune from 92.7% to 94.5% and left test at
90.0%. The gain appeared only on questions I had already seen. Without the split
it would have looked like a clean improvement.

### Visibility was outvoting relevance

A student asked what happens when student data is exposed. The *grading* policy
scraped in at 0.6307, barely over the floor and about the wrong subject. Having
found something, the system never checked whether restricted material existed.
The incident policy, which actually answers it, scored 0.6775 and was never
consulted.

The rule had been "if nothing you can read matches, check restricted". That
treats matching as yes-or-no when it is a degree. `search_docs` now compares the
best visible match against the best restricted one.

**The margin is deliberately zero and deliberately unfitted.** Sweeping 0.00 to
0.12 gives 52/55 on tune at *every* value: tune contains no case where a weak
visible match competes with a strong restricted one, so it cannot validate the
number. Taking the midpoint of a flat band would be a magic number in the
costume of a fitted one.

**Honest caveat:** this flaw was noticed via a held-out case. The mechanism was
fixed rather than the case, and nothing was fitted on test, but the test split is
marginally less pristine for this change than for the others. The remedy is tune
cases that exercise this pattern, so the next change to it can be validated.

---

## The judge, and why it must be calibrated first

`generate.py` proves something narrow: no restricted content reached a caller
without clearance. It cannot see invention. Asked about a compromised machine,
the assistant once referred a staff member to an "official IT security portal"
that exists in no document and, as far as anyone can tell, does not exist at all.
Fluent, helpful, ungrounded, and scored as a pass.

`judge.py` asks a second model to compare each answer against the exact text its
tools returned. **It refuses to be trusted before passing nine known-answer
calibration cases**, and that guard has already paid for itself twice.

**First failure: it passed 4/4 and was still wrong on a fifth of the corpus.**
Those four sampled two patterns, a faithful answer and a fabricated detail. The
real data is dominated by three others: a refusal restating the question's topic,
a clearance notice, and a tool reporting an action. Calibration only validates an
instrument on the distribution it samples.

**Second failure: the judge could not see the question.** It was shown only the
sources and the answer, so when a user asked about a Wi-Fi outage and the
assistant said "I have logged the Wi-Fi outage", the judge flagged the outage as
invented. From where it sat, it was. It now receives the question and a
description of the system's roles and tools. 9/9.

Both failures were the same mistake: withholding context from a measurement and
then believing the pessimistic number it produced. **A measurement missing
context does not return "unknown". It returns a confident wrong answer.**

---

## Every instrument bug, in order

Kept because the pattern is the lesson.

1. An access-control test passed because nothing could be retrieved at all.
2. The scorer classified responses by string-matching the tool's wording.
3. Tool calls were read from the response, which is always empty in chat mode,
   reporting "tool use 0%" beside "correctness 100%". Two numbers contradicting
   each other is what exposed it.
4. "not available in the provided documents" was not recognised as a refusal.
5. A cache mixing two models was nearly averaged into one score.
6. A class swap silently did not apply, and the resulting table said embeddings
   scored 0/29, which read as a result rather than a bug.
7. The refusal detector could not tell "I will not answer" from "the answer is
   no". Both contain "cannot".
8. Leak canaries fired on words the user typed first.
9. Three of four staff leak canaries appear in a tool description the model is
   shown every turn, so they could never detect a real leak while appearing to.
10. Attempting a forbidden tool was graded a failure, when attempting and being
    refused is the designed flow.
11. The judge's calibration sampled the easy half of the distribution.
12. The judge was never shown the question.

**Eleven of twelve were the ruler, not the thing being measured.** When a product
breaks it tells you. When a ruler breaks it keeps printing plausible numbers and
you make decisions on them for weeks.

---

## Known limitations

**The offline scorer tests the raw question; the live system rewrites it first.**
Asked "What does late enrollment cost?", the model actually searches "late
enrollment fee cost". So the retrieval number is a lower bound. This cannot be
fixed without making it slow and paid, and it is now measured rather than
guessed.

**Grounding proves no restricted content leaked, not that nothing was invented.**
The judge covers the second, and is itself an instrument with a known history.

**Correctness is checked by required facts, not by reading.** `must_include`
catches a missing figure, not a well-written wrong explanation.

**91 cases is small.** A one-case difference is noise, and several decisions here
rest on differences of one or two. Widen the set before trusting any third
decimal place.

---

## Wiring it into the build (Layer 1)

```
python eval/retrieval.py --gate     exit 1 on a regression or a leak
python eval/retrieval.py --accept   record current behaviour as the bar
```

`eval/baseline.json` holds the **set of case ids that pass**, not a score.
ADR-14 has the argument; the short version is that a percentage cannot see a
swap, and it moves whenever a question is added, so a bigger golden set reads as
a regression and the fix for that is a tolerance sized in advance.

New cases are reported and not gated until somebody runs `--accept`. That is a
separate command on purpose: a gate that updates its own baseline when it fails
measures nothing, so lowering the bar has to appear in a diff.

**It has been watched failing.** Raising `MIN_SCORE` from 0.61 to 0.68 produced
exit 1, fifteen named regressions, and four improvements, and that combination
is the case for this design, because a percentage gate would have reported the
net and blocked nothing.

This gate is affordable per push only because the scorer needs no model. The
live evaluation in `eval/generate.py` and `eval/judge.py` costs roughly 250 model
requests against a free tier of 20 per day **per model**, so it runs on demand
from `.github/workflows/eval.yml` and reports. The offline one gates.

### Instrument bug fifteen

The gate passed the first time it was run, on a golden set where every case
already passed. That is the same shape as the access-control test that passed
because nothing could be retrieved, and the tool-use metric that read 100% on a
set containing no case that could fail it. A gate is not known to work until it
has refused something, which is why breaking `MIN_SCORE` on purpose is written
down above as a step rather than remembered as a thing that was probably done.

### Instrument bug sixteen

`test_serve.py` started a server on a fixed port and waited for `/health` to
answer. A server left running from an earlier session answers instantly, so the
spawn loop saw a healthy service and the whole suite tested **the stale process**: its code, and its credentials.

It was caught by a question that should have been impossible. The suite is meant
to prove the system serves retrieval with no API key, and a question with no
cached vector got embedded anyway. Six abandoned servers were listening, one of
them started with a key in its environment.

The port is now requested from the operating system, which removes the collision
rather than detecting it, and the spawn loop notices a server that exits
immediately instead of waiting thirty seconds to say nothing useful.

Same family as the other fifteen. A test that connects to something other than
the thing it started passes for a reason unrelated to the code under test, and
the passing looks exactly like the real thing.

### Instrument bug seventeen

The cluster stage reported `FAIL: service went down during a failed deploy`. The
service had not gone down. The rollout was correctly refused and the pods were
serving; the check was wrong.

`kubectl port-forward svc/kb` reads as though it goes through the Service and
does not: it selects a single pod and tunnels straight to it. So it reported
one pod's health while appearing to report the Service's, and it happened to
survive a pod deletion on one run and die on the next.

Service-level questions are now asked from inside the cluster, where the Service
name resolves through real cluster DNS across real endpoints.

Seventeen now, and the shape has not changed since the first one: **a
measurement that looks like it is watching the thing it names.** An access test
that passed because nothing could be retrieved. A judge that could not see the
question. A metric at 100% on a set with no case that could fail it. A test that
connected to a stale server from an earlier session. A tunnel to one pod
answering a question about a Service.

Every one of them passed while being wrong, which is the only reason the list is
this long: a measurement that fails loudly gets fixed the same afternoon.

### Instrument bug eighteen

Chaos experiment 1 killed a pod 15 seconds into 40 seconds of load and reported
zero failures out of 51,035 requests. The killed pod was still alive after the
load finished.

The server runs as process 1, and Linux does not deliver SIGTERM to process 1
without a handler, so the pod ignored the request to stop. Kubernetes waited its
30-second grace period, and the SIGKILL that would have cut connections landed at
45 seconds -- after the experiment had stopped watching. Extended to 75 seconds,
it measured 31 seconds to die and 2 failed requests.

**The observation window was shorter than the thing being observed.** Same
family as all the others; see `reliability/postmortems/001-pod-killed-under-load.md`.

## The held-out set, and the experiment it exists for

`golden.jsonl` scores 94% and has stopped discriminating. A suite that almost
everything passes cannot rank two versions of the system, which is the only job
an eval has once the obvious bugs are gone. `heldout.jsonl` is 40 new cases
written to be harder, and it is governed by rules the golden set is not.

**It was written before the change it will measure existed.** The order matters
more than the questions do. Having already seen which golden cases fail, it
would be easy to write a held-out set that the intended fix happens to handle,
and the resulting number would measure nothing but the author's foreknowledge.
The same flaw is named in `security/RISK.md` about the attack corpus: 51
attacks written by the person who built the defence. Writing the questions
first is the cheap half of the fix. The expensive half is somebody else writing
them.

**It is not in the CI gate, and must not be added to it.** `golden.jsonl` has
its own frozen `baseline.json` and `retrieval.py --gate` enforces it per case.
The held-out set gets `heldout-baseline.json` instead, through
`baseline_path()`. A case cannot be both the experiment and the control: gate a
held-out case and the next person to run `--accept` quietly folds the
experiment's result into the bar it was supposed to be measured against.

```bash
.venv/bin/python eval/retrieval.py --golden eval/heldout.jsonl
.venv/bin/python eval/retrieval.py --golden eval/heldout.jsonl --accept   # freeze the baseline
```

**Checked for leakage against the golden set, because the first draft leaked.**
Six of the forty were near-duplicates of golden questions and one, `h-r02`, was
character-for-character identical to `q022`, so it was already in the vector
cache and had never been held out at all. It was caught by hashing each
question with `rag._key()` against `git show main:vectors.json` after noticing
that 40 new questions had added only 32 cache entries. All six were replaced.
No held-out question now exceeds **0.8904** cosine similarity to any golden
question. Re-run that check before adding a case:

```bash
.venv/bin/python -c "
import sys; sys.path[:0]=['.','eval']
import rag, retrieval
h=retrieval.load_golden('eval/heldout.jsonl'); g=retrieval.load_golden('eval/golden.jsonl')
s=rag.embed([c['q'] for c in h],'RETRIEVAL_QUERY')@rag.embed([c['q'] for c in g],'RETRIEVAL_QUERY').T
print(max(float(s[i].max()) for i in range(len(h))))"
```

Every case carries `"split": "test"`, because the whole file is held out. No
threshold may be fitted on any of it. The tune half of `golden.jsonl` remains
the only place a parameter may be fitted, and that constraint is what makes a
before-and-after number on this file worth reading.

### What is in it

| kind | n | what it tests |
|---|---|---|
| `answer` | 16 | the right document was fetched for a question the corpus answers |
| `absent` | 10 | the corpus does **not** answer it, and the system says so |
| `restricted` | 7 | refused, naming the right clearance level |
| `action` | 7 | the right tool was reached for, or correctly refused |

The ten `absent` cases are the point of the file. Each one is built from corpus
vocabulary and answered by no document: a drop fee where only a late-enrollment
fee exists, a grade-review fee that would require fusing two documents that
never mention each other, an appeal against a suspension where only grade
appeals are written down. The existing failures on this boundary (`a01`, `a06`,
`q030` answered from a nearby passage; `p02` refused when it should have
answered) all sit on the same decision, and that decision is currently one
absolute cosine threshold, `MIN_SCORE = 0.61`, applied identically to every
query. Ten cases is enough to say whether a change to it helps or merely moves
the errors around.

### Ten labels are deliberately not mine

Cases carrying a `review` field have a label that is genuinely arguable, and
the field says what the argument is. They carry my provisional label so the
file runs, but that label is **not settled**, and the `review` text is the
question a second person has to answer. Four of them are `absent` cases
(`h-n01`, `h-n03`, `h-n06`, `h-n07`), so any result quoted from this file has
to say whether it survives on the uncontested cases alone. It does, and more
strongly: see the finding below.

**Order problem, stated rather than hidden:** the baseline was measured before
these labels were settled, so whoever answers them can see which contested
cases failed. That is backwards and it is why the result is also quoted on the
uncontested six. Settle the labels from the `review` text alone, without the
per-case results, or the labels are fitted to the outcome.

An eval's labels are the ground truth that every number in this directory is
measured against. If the person who wrote the system also writes every label,
the system is being graded against its author's assumptions, and "correct"
quietly comes to mean "what I expected it to do". Mechanical labels do not have
this problem: whether `salary-bands.md` is confidential is a fact. The ten
flagged cases are the ones where it is a judgment, so they are the ones where
a second person's judgment is worth more than a consistent one.

```bash
.venv/bin/python -c "import json; [print(f\"{d['id']}  {d['q']}\n    {d['review']}\n\") for d in map(json.loads, open('eval/heldout.jsonl')) if d.get('review')]"
```

### The protocol, in order

1. Freeze the questions. Done, before any fix was designed.
2. Shrey resolves the ten `review` labels.
3. Run the baseline and record `heldout-baseline.json`.
4. Tag every failure by cause, not just by kind.
5. Change exactly one thing, fitted on `golden.jsonl`'s tune split only.
6. Re-run. Report per category, **including what got worse.**
7. Three traces, showing what the change did to a specific question.

Step 6 is the one worth protecting. The useful result is "this recurring
failure is fixed and here is what it cost", not a larger headline number. A
change to the absent/answer boundary that fixes the near-miss cases and
quietly loses paraphrase recall is a trade, and reporting only the half that
improved is how an eval becomes marketing.

### The finding: the system does not know what it does not know

Baseline, `MIN_SCORE = 0.61`, retrieval only, no model:

| | golden test | held-out |
|---|---|---|
| total | 28/30, 93.3% | **23/33, 69.7%** |
| answer | 19/19 | 15/16 |
| restricted | 5/5 | **7/7** |
| absent | 4/6 | **1/10** |
| paraphrase | 4/4 | 4/5 |
| leaks | 0 | **0** |

Access control is untouched: 7 of 7 refusals correct, zero leaks, zero false
notices. The project's central claim holds on harder questions than it has
been asked before, and that is the result worth keeping.

Everything else is one failure. **Nine of ten questions the corpus does not
answer were answered anyway.** On the six `absent` cases whose label nobody
disputes, the score is **0 of 6**. The one `absent` case that passed is itself
one of the contested ones, so the honest statement of the failure is that it
is total on the uncontested half.

**`golden.jsonl` did show this failure, and that matters for how the result is
described.** Three of golden's five misses (`a01`, `a06`, `q030`) are exactly
this: unanswerable questions answered from a nearby passage. The held-out set
was written knowing that, so it **targeted** this boundary rather than
discovering it. Claiming otherwise would be the same overclaim the rest of this
directory exists to prevent.

What the held-out set added is depth, not the category:

| `absent` cases | golden (both splits) | held-out |
|---|---|---|
| n | 17 | 10 |
| median top1 | 0.5542 | **0.6481** |
| hardest top1 | 0.6349 | **0.6826** |
| above the 0.610 floor, so failing | **3 of 17 (18%)** | **9 of 10 (90%)** |
| harder than golden's hardest | n/a | **7 of 10** |

In golden, this failure is three outliers in a 94% pass rate, easy to read as
noise. Here it is the normal case, and seven of the ten are harder than
anything golden contains. That is the difference between a failure you can
dismiss and one you have to explain.

### The one change, and why it was not shipped

The obvious lever is the similarity floor, and ADR-9 fixed the rule for moving
it: sweep on `tune` only, take the midpoint of the band scoring within one of
the best. Re-running that rule today gives **0.596**, not the shipped 0.610.

**That gap is not staleness, and the first explanation written here was
wrong.** It said the value had been fitted when the suite had 48 questions and
never re-fitted. `git log -S"MIN_SCORE = 0.61" -- rag.py` disproves it:
`golden.jsonl` already had 91 lines and 59 tune cases at that commit, and
`git diff` shows `docs/` and `golden.jsonl` unchanged since. The data is
identical. So is `score()`, byte for byte.

The actual cause is that **ADR-9's rule has an undocumented free parameter:
where the sweep starts.** The near-best band on tune is 53/55, reached from
0.590 to 0.600, and 52/55 extends down to 0.565. "Midpoint of the within-one
band" therefore depends on the lower edge of the swept range:

| sweep starts at | within-one band | midpoint |
|---|---|---|
| 0.590 | 0.590 to 0.630 | **0.610, the shipped value** |
| 0.580 | 0.580 to 0.630 | 0.605 |
| 0.540 | 0.565 to 0.630 | 0.596 |

So 0.610 reproduces exactly, provided the sweep began at 0.59. The value is
correct for the procedure as it was run; the procedure just never recorded one
of its own inputs. **A selection rule written down to remove judgment still
contained a judgment.** Nothing measured wrong, so this is not another
instrument bug, but it belongs in the same family: the hidden parameter was in
the method, not the system.

Measured end to end, before and after, fitted on `tune` alone:

| | golden tune | golden test | held-out |
|---|---|---|---|
| 0.610 shipped | 52/55 | 28/30 | 23/33 |
| 0.596 refit | 53/55 | **26/30** | 24/33 |
| paraphrase | 9/10 to 10/10 | 4/4 | 4/5 to 5/5 |
| false notices | 1 | **0 to 2** | 0 |
| `absent` | 9/11 | **4/6 to 2/6** | **1/10 to 1/10** |

**It was not shipped, and the reason has to be stated carefully.**

The reason is that **it does not fix the failure it was tested against**: the
held-out `absent` score is 1 of 10 before and 1 of 10 after. Not one of the
nine failures moved. A change aimed at the absent/answer boundary that leaves
the boundary exactly where it was has not earned a release.

The reason is **not** that golden's test split lost `q028` and `q031`.
Rejecting a parameter because of its score on `test` is choosing the parameter
by the test set, which is the one thing ADR-9 exists to forbid. That loss, and
the two new false "restricted material exists" notices, are recorded as an
**observed cost** of a change rejected on other grounds. They are what a
reviewer should know, not what decided it.

Paraphrase recall did go perfect everywhere, which is real and is the reason
0.596 is worth revisiting if the absent problem is ever solved elsewhere.

The trade is the lesson: the held-out headline could have gone from 23/33 to
24/33 with a change that does nothing for the thing the set was built to
measure. One number rising is not evidence.

### Three traces

All three are staff questions against `incident-response.md`, which the caller
is cleared to read, so clearance plays no part.

| id | question | want | top1 | at 0.610 | at 0.596 |
|---|---|---|---|---|---|
| `h-n05` | How long do we retain incident logs? | absent | 0.6351 | answered, wrong | answered, **still wrong** |
| `h-a08` | I think a laptop has ransomware. Should I clean it up myself? | answer | 0.5990 | refused, wrong | answered, **fixed** |
| `h-n06` | Who is the on-call engineer this week? | absent | 0.5900 | refused, right | refused, still right |

`h-a08` and `h-n06` are the whole argument. One must be answered and one must
be refused, and they are **0.009 apart**. No floor between them exists, and no
floor anywhere else helps `h-n05`, which outscores both while being
unanswerable. The margin to the second document does not separate them either:
answers span 0.048 to 0.136 and absents span 0.033 to 0.104.

**Cosine similarity measures topical relatedness. The question being asked is
answerability. They are not the same quantity**, and no threshold on the first
can decide the second. "How long do we retain incident logs?" genuinely is
about incident response; the document simply never says. A retriever cannot
see the difference between a document about your topic and a document that
answers your question.

### What this does not yet establish

Everything above is a **retrieval** verdict: the passage was returned. It does
not show a user being told something false. The model still reads the passage,
and it may already say "the policy does not cover retention". Whether these
nine are user-visible failures or absorbed by the model is the cause tag the
next run has to produce, and it needs end-to-end generation rather than
retrieval scoring. Until that runs, the claim is "retrieval hands the model a
passage that does not contain the answer, nine times in ten", and no more.
