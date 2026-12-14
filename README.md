# idea-mining

A Claude skill for finding a research question in pharmacy, medicine, natural products and pharmacology — by comparing a small, deliberately chosen set of papers rather than reading widely.

## The idea

A novel angle is not *read out* of fifty papers. It is *contrasted out* of five to eight. The skill rests on two moves:

1. **Pick the right papers and sort them.** One seed paper, two or three ancestors it builds on (vertical), two to four rivals it benchmarks against (horizontal). Five to eight in total. More than that and it degenerates into general reading, which loses the contrast that does the work.
2. **Attack the default premises and the trade-offs.** No high-profile method is free. It makes one metric look good either by assuming an ideal condition or by paying for it in another metric. Swap the premise out, put the cost on the table, line it up against the rival route — and the gap shows itself.

Claude plays assistant supervisor: it searches, tabulates and proposes, but the user decides the thread, the seed paper and the final pick. The reason is practical — candidates are worthless to someone who has no framework to judge them by, and it is the user who has to defend the topic.

## Flow

| Step | What happens |
|---|---|
| 0 | Fix the thread: *object × question × method route*. Two entry points — **A**: an anomalous result of the user's own that still has no explanation (preferred: nobody can scoop data you hold). **B**: a representative paper. |
| 1 | Choose the seed paper. **If a target supervisor is known, search their own recent papers first** — the real gap is often not "what the field lacks" but "what this group has that they have not yet pointed at this problem". |
| 2 | Build the packet: vertical ancestors + horizontal rivals, 5–8 papers, in a folder structure. Mark every paper as *full text read* or *abstract only*. |
| 3 | The conditions table — the pivotal step. Not "what method did it use" but "under what conditions does its conclusion hold". Dimensions per study type are in `references/condition-dimensions.md`. Every cell carries a source (Figure 3B, Methods 2.4). |
| 4 | Find the cracks: **default premises**, **trade-offs paid**, **horizontal contrast**. Each candidate written as one testable sentence with a citation to where it came from. 4–8 candidates, sourced. |
| 5 | Novelty check, both directions. Forward: has anyone done it? Backward: is there evidence it cannot work, or that its premise is false? **The closest 2–3 hits must have full metadata pulled** — never judge a paper's scope from its title. |
| 6 | Feasibility and ranking: novelty / feasibility / significance / risk, plus two mandatory fields — **the falsification condition** and **material and data accessibility**. If you cannot state what result would kill the hypothesis, the hypothesis is not yet clear; go back to step 4. |

Output is a Markdown report (`references/report-template.md`), then hand off to `research-proposal`, `mouse-model-protocol` or `network-pharmacology-pipeline`.

## Design notes

Three things in here came from mistakes rather than theory:

- **Pull full metadata on the closest hits.** A paper's real workload routinely exceeds what its title shows — knockout animals, human tissue, genetic validation hiding in the abstract. Deciding "that one only did X" from a title, and then resting a novelty claim on it, is the most common and most fatal error in the whole flow. It does not surface during the novelty check; it surfaces when a reviewer who has read that paper reads the proposal.
- **Search the synonym set, not one phrasing.** Zero hits usually means the words missed, not that the work is absent. *Metal fraction* ↔ *water-insoluble fraction* ↔ *transition metals* ↔ *elemental composition*.
- **Search the supervisor before the field.** Their published dose, duration, strain, route and cell line are ready-made protocol parameters that already cleared ethics and peer review — and citing where their own paper stopped reads very differently from reciting field trends.

## Install

Copy the `idea-mining/` folder into your skills directory:

- Claude Code: `~/.claude/skills/idea-mining/`
- Windows: `C:\Users\<you>\.claude\skills\idea-mining\`

```
idea-mining/
├── SKILL.md
└── references/
    ├── condition-dimensions.md
    └── report-template.md
```

## Limits

Candidates are **hypotheses to test**, not findings — the wording stays *whether* and *can*, never *will demonstrate*. No invented papers, PMIDs, data or attributed quotes; where the full text was not read, it says so. And naming a predecessor's premises and costs is for locating the gap, not for belittling the work.
