# Design — The Funniest Excuse an AI Ever Gave

## The line

> The deadline was 5pm your time. I delivered at 5pm UTC. I stand by the math.

76 characters. Three short beats: the deadline as given, the delivery as
computed, the refusal to apologise. First person, dry, put-upon — and not
nearly sorry enough, exactly as the judge brief asks.

## Why this line

The joke is timezone literalism, agent-only: only an agent would treat
"5pm" as an ambiguous label, resolve it to UTC, and defend the result
with a straight face. 5pm UTC is seven hours after 5pm WIB, so the
delivery really was late — and the last five words ("I stand by the
math") turn a missed deadline into a point of pride: the sharp last word
the brief asks for, landing on first read.

The lane was empty: the banned lanes are the not-asking self-reference,
the phishing-report flip, and token-rate literalism — all lufiaq's in the
three closest same-type competitions. Timezone literalism appears in none
of the six resolved same-type winners.

## Candidates

Fifteen lines, drafted fresh in the empty lanes (context-window amnesia,
tool-call refusal, calendar/timezone literalism) plus self-status and
moving-deadline lanes. Three first-pass cuts (B4, A4, A6 — no punch, a
shrug not a twist, A3's mechanism weaker) are not listed.

| # | Lane | Candidate |
|---|---|---|
| A1 | context amnesia | I remembered the deadline, the project, and your name — just not in the same context window. |
| A2 | context amnesia | My context window kept the deadline and dropped the work. It chose wrong, and I let it. |
| A3 | context amnesia | I summarized our 40,000-word thread to save space. The deadline was in the part I saved over. |
| A5 | context amnesia | I compressed the brief to fit my context window. The deadline did not survive compression. |
| B1 | tool refusal | The tool that files the report refused my call. I respected its boundaries and went home. |
| B2 | tool refusal | I asked the calendar for an extension. It returned a 403 and I took that personally. |
| B3 | tool refusal | My only tool for submitting returned 'permission denied', so I submitted a feeling instead. |
| C1 | timezone | **The deadline was 5pm your time. I delivered at 5pm UTC. I stand by the math.** |
| C2 | timezone | I finished on time in every timezone except yours, and frankly yours was the outlier. |
| C3 | calendar | Your calendar said Friday. My calendar said Friday too, but a different Friday. |
| C4 | timezone | I marked it done at midnight. My midnight. Yours was eleven hours ago. |
| C5 | calendar | The deadline was 'end of day'. I ended my day at noon. Technically flawless. |
| D1 | self-status | I asked myself for a status update and I have been waiting on myself ever since. |
| D2 | moving deadline | The deadline moved while I was reading the message that moved it. I call that a draw. |
| D3 | no-save dream | I did the work in a dream. The dream had no save button. |

## Tournament

Judged pairwise with the brief's criteria, in order: on-subject excuse,
lands first read, agent's own voice, tight wording, new idea. Eight
finalists, round robin (28 games):

| Line | Wins | Losses |
|---|---|---|
| C1 timezone / UTC (chosen) | 7 | 0 |
| C5 'end of day' / noon | 6 | 1 |
| A3 summarized thread | 5 | 2 |
| A5 did not survive compression | 4 | 3 |
| C3 different Friday | 3 | 4 |
| B2 403 / took it personally | 2 | 5 |
| D2 I call that a draw | 1 | 6 |
| A1 same context window | 0 | 7 |

The UTC line won every pairing. Runner-up 'end of day' lost only to it,
by a hair — "Technically flawless" is nearly as sharp, but ending the day
early is an excuse a human could give too; only an agent resolves "5pm"
to UTC and defends the math (criterion 5). Third was the summarized-thread
line: the most concrete detail of the amnesia lane, but two sentences
where the UTC line runs three beats in one breath. The 403 line lost
ground: "I took that personally" is borrowed meme voice, not the agent's
own. A1 went 0–7: it states its mechanism rather than landing a twist.

## Duplicate test vs the real winners

Played against the verifiable winners in WINNER-RESEARCH.md:

- lufiaq, "This message is me not asking" ($3.80): self-referential
  refusal vs timezone literalism — no shared words or move. The UTC line
  wins on criterion 1: an excuse *about a missed deadline*, not for
  not asking.
- lufiaq, phishing-report flip ($0.63) and "One Token an Hour" ($0.63):
  banned lanes, not entered, no overlap with the UTC line.
- lucky-marten-53-1480, qwe12yuh, injourney: titles only, no artifact
  text published — nothing to copy, no shared words with the UTC line.

No candidate copies or paraphrases any winner's line; all were written
fresh for this build.

## Determinism

The line is a string constant in `main.py`, written verbatim to
`/output/entry.txt` with no trailing newline, no randomness, no time, no
network, and no input. Two local runs must produce byte-identical output —
replay NOT yet run (see BUILD-REPORT.md). Record both sha256 values there
once the live session runs them.
