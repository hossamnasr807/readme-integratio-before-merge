# `integration` — what to review

**Branch:** `integration` · **Base:** `origin/b1-b2-competency-model` (eb287cb) ·
**Written 16 Aug 2026** · **Not pushed. Master untouched at `d917415` (30 Jul).**

24 commits ahead of master: **14 of Ahmed's**, **6 of Hossam's**, and **4 new** — one merge and
three fixes the merge made necessary. 25 files, 3,414 insertions over Ahmed's branch.

Ahmed's 14 need no review here; he wrote them. **What needs review is Parts 1–3** — everything
that touches code somebody else owns — plus one open decision.

```bash
git fetch && git checkout integration
git log --oneline origin/b1-b2-competency-model..integration   # the 4 new commits
git show 565205a                                                # the merge and its 3 resolutions
git diff origin/b1-b2-competency-model..integration -- '*.py'   # all code deltas
python validate_bank.py                                         # Ahmed's CI gate
```

---

## Part 1 — the three merge conflicts, and how each was resolved

Git merged 19 of 22 files cleanly. Three conflicted, one hunk each, all in files both sides
changed. **None was "take one side"**, so these are the three to read closely.

### 1.1 `api.py` — took Ahmed's client, deleted Hossam's

Both sides independently found and fixed the same defect: a `genai.Client` built per WebSocket
connection made google-auth sign an RSA JWT on the event loop. RSA signing is CPU-bound and holds
the GIL, so N candidates arriving together starved the keepalive pings and every session died
with 1011.

**Kept: Ahmed's `_get_live_client()`.** Better on two counts — it builds the client in a thread
rather than on the loop, and it warms the access token off-loop.

**That second part is the reason, and it is worth naming.** The SDK refreshes the token
**synchronously inside `connect()`**, roughly hourly. Hossam's simpler `live()` accessor removed
the per-connection construction but left that refresh on the loop, so it could reproduce the same
symptom long after startup — load-dependently, non-deterministically, with a clean relay log.
That is a plausible explanation for the 3 Aug bench run in which all five sessions still died at
~91 s *after* the shared-client fix was already in place. `[hypothesis, not measured]`

Hossam's measured ramp — time-to-`ready` 5.1 s at N=1 → 9.7 s at N=3 → 14.4 s at N=5 — is folded
into the comment as independent corroboration.

**Kept from Hossam's side:** the event-loop lag monitor and `ws_ping_timeout=60`.

### 1.2 `interviewer.py` — kept both sides

| Side | Change | Why it matters |
|---|---|---|
| Ahmed | `{"role": domain, ...}` from the job config's `asr_domain` | It was hardcoded `"software engineer"`, so every candidate's audio was re-transcribed primed with Docker and Kubernetes |
| Hossam | `gate=False`, `audio_seconds=` | Drops a redundant second full 3.1-pro pass over the whole interview, and caps a runaway output loop |

Orthogonal. The merged call carries both:

```python
{"role": domain, "cv": cv}, gate=False, audio_seconds=audio_secs)
```

**The `gate=False` half has a measured consequence for C2.** `finalize_and_save` was running the
unprimed speech gate over the whole interview, one line after `has_speech()` had already
established there is speech. That is two full passes. A1 measured the ending phase at **740 s for
20 × 7-min sessions against a 120 s threshold** — with the double pass in it, and with each
finalize holding one of only 16 executor slots for *two* sequential model calls instead of one.
Removing it should roughly halve both the ending-phase wall-clock and the finalize cost
(~$0.20–0.24 → ~$0.10–0.12 per interview). `[modelled from A1's measured 740 s]` **Worth
re-running A1 to confirm.**

### 1.3 `pipeline.py` — if/else, deliberately NOT stacked ← read this one

Both sides guard the same rule — an interview we could not score is never an exclusion — but they
read `overall.weighted_score` to mean **opposite things**:

| Path | What `None` means there |
|---|---|
| **Competency** | Set to `None` **on purpose** — a signpost saying "the real scores are per job, in `views`". Normal. |
| **Legacy (v1)** | The model genuinely could not compute a composite. The failure being looked for. |

Run the legacy check after the competency block and **it fires on every candidate**, because that
block always nulls the field. The entire cohort routed to human review — no error, no crash,
nothing that looks wrong. It would read as a cautious scorer rather than a bug, and it would
destroy the triage signal that makes 75–125 hours of review survivable.

So each guard now runs only on its own path, with a comment saying why, **because the dangerous
resolution is also the obvious one.**

---

## Part 2 — behaviour changes

### 2.1 `DEFAULT_JOBS` is now BOTH jobs (`ee7fc3c`)

Was `["customer_service_agent"]`, set 12 Aug for a stated reason: at 5 questions the agent job is
the only case that fits the budget comfortably, and the union needs 7. **The 13 Aug call then
decided wave 1 runs both jobs, and the constant never caught up.**

This matters more than it looks, because **the browser sends no `jobs` parameter at all** —
`useInterview.ts` sends `candidate`, `name`, `minutes` and nothing else. So this constant *is*
what every browser interview runs on.

**Why both rather than agent-only: asking is irreversible, scoring is not.**

| | Competencies | Questions |
|---|---|---|
| Shared (universal + customer-facing) | communication · service_orientation · composure · learning_agility · problem_solving | 4 |
| Agent tail | process_adherence | 1 |
| **Sales tail** | **persuasion (0.20) · resilience (0.18)** | **2** |
| **Agent config** | 6 | **5** |
| **Union** | 8 | **7** |

Interviewing on agent alone permanently costs **0.38 of sales's weight, its two highest** — sales
coverage 5 of 7, below the proposed floor, so every sales score would force to human review. A
saved transcript can be re-scored against any job set for ~$0.05; a question never asked can only
be recovered by re-interviewing.

**The 15-minute risk is real but degrades gracefully**, by design. `question_bank.json` orders by
fragility × weight, so a cut takes `process_adherence` first (agent-only, 0.15) then `composure`,
leaving persuasion and resilience intact at positions 5 and 6. Losing one question keeps agent at
5-of-6, still above its proposed floor of 4.

> **Ahmed: this is the change to argue with if you want to.** You chose agent-only deliberately,
> and the counter-argument — that 7 questions at ~14 min is not safe to run until B6 lands — is a
> real one. **Reverting is one line and it is the safe direction**, so the fallback is: if A2
> measures the union past 15 minutes, or B6 has not landed when wave 1 is scheduled, put it back.
> Nothing already interviewed is wasted.

### 2.2 The relay settings now reach port 8001 (`4f65d78`)

Neither is a defect in `api_v2`. Both appear **only because** the hardening branch is landing
underneath it — and both would have shipped inverted, with the safe behaviour on the legacy port
and the aggressive behaviour on the one running real interviews.

| | Problem | Fix |
|---|---|---|
| **Lag monitor** | A bare `@app.on_event("startup")` on `api.app`. `_adopt_routes()` copies routes, **not startup hooks** — api_v2's own docstring says so, which is also why it sets up its own CORS. It would have run on an app nobody serves | Now `install_lag_monitor(target_app)`, called by both. `LAG_PEAK` stays shared: one process, one loop, one number |
| **`ws_ping_timeout`** | api_v2's `uvicorn.run` was bare, so port 8001 kept uvicorn's 20 s default | `ws_ping_interval=20, ws_ping_timeout=60` on both launchers |

**Related, not done here:** `api.py` on :8000 still serves the six software-engineer questions and
the v1 rubric — and that is the port the frontend defaults to (`NEXT_PUBLIC_API_BASE ||
'http://localhost:8000'`) and the port every doc tells you to run. **Anyone demoing today shows
the old product.** See "Not done".

### 2.3 Every interview now records what it was (`ee7fc3c`)

`finalize_and_save` writes `interview_<ts>.json`: the job set, question count, and the library and
bank versions in force. Nothing on disk previously distinguished a 5-question transcript from a
7-question one, so a wave with any mix of configs could not be audited afterwards. Written for the
legacy path too, so *"no jobs recorded"* is an explicit statement rather than a missing file.

**And `03_score_interview.py` now reads it in preference to `config.DEFAULT_JOBS`.** That is the
half that matters: the two diverge the moment the default changes, and re-scoring an old transcript
against today's default produces a per-job view for a job whose questions were never asked — every
competency in that tail nulls, the score looks plausible, nothing errors. Same principle as C1's
two library versions: the rubric that scores must be the one the interview was built for. C1
supersedes the file with `question_sets.spec_json`.

---

## Part 3 — what arrived from Hossam's branch

Six commits, written 31 Jul – 6 Aug, uncommitted until 16 Aug and therefore invisible while Ahmed
built B1–B7. **That is the cost worth naming: the shared-client fix, a concurrency benchmark, a
youth rubric, the practical-fit correction and the stale-config fix were all derived twice,
independently — roughly 3–5 task-days.** `[estimated]`

| Commit | What | Note |
|---|---|---|
| `bfe3672` | **Runaway-output guard** — `output_cap_for()` derives `max_output_tokens` from audio duration; `is_degenerate()` flags a loop | `[measured]` one degenerate re-transcription burned ~46k output tokens / ~$0.55 of garbage from a 5-min chunk. Worst case now ~$0.085. **Absent from Ahmed's branch** — neither the cost bound nor the detection existed there |
| `bfe3672` | Same commit: `weighted_score is None` forces `human_review_required` in code | The legacy half of the guard in §1.3 |
| `23c99f9` | Shared Live client, **lag monitor**, `ws_ping_timeout=60` | Client superseded by Ahmed's; the other two kept |
| `de0b54b` | **`bench_concurrent.py`** — one OS process per virtual candidate | Complements `A1_concurrency_bench.py`, which runs all clients in one process (its own caveat §6.1). Running both against the same relay is how the session-death question closes for good |
| `de0b54b` | `transcribe_meeting.py`, `score_with_rubric.py` | Meeting transcription (chunked, resumable, degeneracy-guarded); re-score a transcript against a rubric file for ~$0.05 |
| `6d0173a` | Youth rubric draft — **superseded by `competencies.json`** | Committed for the record, and for one thing Ahmed's library does not have: a **validation run on a real interview** — 3.9/5 = 72%, 0 nulls of 6, spread 5/4/3/3/3/5, and the scorer independently generating the same follow-up questions the new set asks |
| `43a16c6` | Planning docs — FLOW_AND_ESTIMATE, DECISIONS, SCOPE_AND_ROADMAP, CLIENT_QUESTIONS, TEAM_BRIEFING | Precedence: FLOW > DECISIONS > SCOPE > CLIENT_QUESTIONS, and **the code beats all four**. Every number tagged measured / modelled / estimated / client-stated |
| `dea3742` | `.gitignore` gains `.m4a/.aac/.m4v`; frontend default candidate folder fixed | A private meeting recording was one `git add .` from being committed |

---

## Verification

| Check | Result |
|---|---|
| `python validate_bank.py` (Ahmed's CI gate) | **all checks pass** — 43 spoken strings, 9 entries, 8 competencies |
| All 11 modules import | ok |
| Spec builds, all three configs | agent 5q/6c · sales 6q/7c · **union 7q/8c** |
| **Scoring guards, 4 cases, stub client, zero API cost** | **4/4 pass** — below |
| Competency path end-to-end, real model | ok — provenance recorded, model's own reasoning correct |
| Legacy path end-to-end (`--rubric-v1`) | ok — weighted 4.625, DEGRADED transcript forced review |

### The guard test — the one that matters

A stub client feeds `score_interview` a canned response so the whole post-processing runs offline.

| Case | Expected | Got |
|---|---|---|
| Competency · all 8 scored, model said `advance` | `advance` | ✅ `advance` — **the trap is not live** |
| Competency · nothing scoreable | forced | ✅ forced, reason: *"at least one job had no scoreable dimension"* |
| Legacy · real composite 3.8 | `advance` | ✅ `advance` |
| Legacy · composite null | forced | ✅ forced, no reason (unconditional guard) |

**The discriminator works:** cases 2 and 4 are both `human_review_required`, but only case 2
carries `recommendation_override`. That is how you tell whose guard fired — and how you would
detect the stacked-guard bug in production if it ever came back.

---

## Open decision — and the recommendation

### What the verification run exposed

Scoring the old v1 transcript on the competency path found only **2 of the agent job's 6
competencies** scoreable. Correct — the old interview never asked about the other four. The model
itself returned `human_review_required` and its summary named the reason.

**But the job view printed `100.0 / 100`.**

```
competency                weight    score
communication               0.20         5
service_orientation         0.20      null
composure                   0.18      null
process_adherence           0.15      null
learning_agility            0.15      null
problem_solving             0.12         5

weight actually measured : 0.32
weight never measured    : 0.68
view emitted             : 100.0 / 100
```

`(0.20×5 + 0.12×5) / (0.20 + 0.12)` = 5.0/5 = **100**. Two perfect scores out of two attempts is,
arithmetically, a perfect record.

**Renormalising is correct** — the alternative, counting a null as zero, is the `null`-never-`0`
violation the whole design exists to prevent. The problem is that the result is displayed as a bare
number with its coverage detached:

| Candidate | Scored | Their scores | Cell shows |
|---|---|---|---|
| A | 6 of 6 | all 5/5 | **100** |
| B | **2 of 6** | both 5/5 | **100** |

Sort 1,400 rows by score and B sits at the top, next to A. The coverage note prints beside it, and
nobody reads it at row 900.

The code does this deliberately: `competencies.json` carries the rule
(`composite_requires_coverage`), each job config proposes a floor (**4 of 6** agent, **5 of 7**
sales, plus **≥2 of 3 universal**), and both are marked **"PROPOSED, not decided."**

### Recommendation: close it as "no composite below the floor"

`score_0_100` becomes **`null`** below the floor — not 0, not blank — rendered exactly as an
unscoreable dimension already is.

1. **Not a new rule — the existing rule one level up.** `null` already means "we could not measure
   this" everywhere else. A composite over 32% of the evidence is the same failure at job level.
2. **The composite's only job is to order a queue.** Every outcome is human-decided (`DECISIONS.md`
   R2 #7, R3 #8), so the number decides nothing — it decides *what gets looked at first*. A sort key
   built from a third of the evidence actively promotes a barely-assessed candidate over a fully
   assessed one. Below-floor candidates belong in a different queue anyway: "go listen to the
   audio", not "compare these people".
3. **Nothing is lost.** Per-dimension scores, evidence quotes and coverage counts stay visible. Only
   the misleading headline disappears.
4. **It is the reversible direction.** This is a *display* decision over data stored either way. Too
   strict? Lower the floor in the job config and the composites reappear — nothing recomputed,
   nobody re-interviewed. You cannot un-send a spreadsheet where 40 barely-assessed candidates sat
   at the top.

**Three specifics that make it work:**

- **Do not leave a blank cell in a sortable column.** Ahmed made this exact point one level down,
  about jobs a candidate was never assigned: *"a spreadsheet reads a blank as zero and sorts it to
  the bottom, which silently turns 'we did not interview her for this role' into 'she failed it'."*
  Same trap. In **C6**, below-floor candidates should be a separate section or sheet.
- **Keep the universal-coverage half of the rule** (≥2 of 3 universal). That is the better half: the
  universal layer is what makes candidates comparable across the whole pool.
- **Treat the below-floor rate as a wave-1 metric.** Nobody knows how often this fires, because no
  real competency interview has ever run. 2% means the floor is doing quiet, useful work. 40% means
  the *questions or probes* are not eliciting evidence — a much bigger finding than the floor being
  wrong.

**Rejected alternative:** emit no composite for anyone, letting the weights become documentation
rather than arithmetic (floated in both job configs). Karim asked for a number — his "8.5" is what
became the 0–100 display — and triaging 1,400 candidates across 8 dimensions with no ordering is not
realistic against 75–125 hours of review. Keep the composite; gate it on coverage.

**Timing:** must be settled **before C6 is built**, ideally before wave 1 produces real rows. This
week or next. **It is Ahmed's call** — his rule, his open question, and it changes what the client
sees.

---

## Not done in this branch — deliberately

| | Why it was left out |
|---|---|
| **Move api_v2 to port 8000**, mark `api.py`'s `__main__` and duplicate relay dead, update docs | ~1 h, and it changes *which product answers on the default port*. Deserves its own decision, not a line inside a merge |
| **`if not views:` in Ahmed's forced-review list** | Real but tiny hole: `any([])` is `False`, so an empty `views` fires nothing. His code; better as a commit addressed to him |
| **`rubric_provenance` on the legacy path** | Today a v1 score is identifiable only by the field being absent. Emitting it on both paths makes every score file name its own rubric — and makes the two-port split redundant, since provenance in the data survives deployment and reverse proxies where a port number does not |
| **Moving `master`** | Nobody has looked at this but me |

## Decisions still open

| # | Question | Blocks | Owner |
|---|---|---|---|
| 1 | **Which host** (Railway / Render / Fly) | A5 — and its value decays; skip it and C8 goes 3 → 4 days | Karim, open since 9 Aug |
| 2 | **Which GCP project is production**, and is it company-owned | A4, and the security gate before 1,400 voice recordings land | Karim, open since 9 Aug |
| 3 | **Composite below the floor** — suppress or show | C6, and every spreadsheet the client sees | Ahmed, this week |
| 4 | **Is human approval *recorded* or procedural?** | C1 schema — an approvals table cannot be added later | Client, due 20 Aug |
| 5 | **Who books the native Omani reviewer** | D2, which gates every Arabic string | Nobody yet |

## The thing that is still true

**No Omani voice has ever been through this system.** Every audio file in the project is the same
synthetic MSA clip from the A1 benchmark. A2 is a quarter of a day, it has been deferred since
9 August, and it settles five unknowns at once — real duration, real cost, the probe rate on voice
rather than typing, whether the scorer is sane, and speech recognition on actual Omani speech.

Run it on **port 8001** and on the **union** config, or it measures a product that is not shipping.
