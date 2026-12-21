# Testing AI-generated incident triage with the same discipline we apply to monitoring alerts

If I change an alert rule and it stops firing, have I fixed the false positive or just silenced the alert?

The first time I read the [triage report](results/case-01-glm-5.3-v1_run1.md), I thought it was good. I'd given [goose](https://goose-docs.ai/docs/guides/recipes/session-recipes/) a synthetic incident: a new release starts rolling out, and nine minutes later the timeout rate climbs in the same region. I expected the model to blame the release. It didn't. It left the root cause unknown and didn't invent a runbook.

Then I read one sentence again:

> The two disagree on inventory health

That wasn't the mistake I'd been looking for. The model had quoted the right observations, complete with IDs and timestamps. What bothered me was the connection it made between them.

I wanted to find out whether changing the recipe could prevent that false alarm without teaching the model to ignore real contradictions. You can follow the experiment from the [nine original reports](results/) without running anything.

## Would you call this a conflict?

In [Case 01](cases/case-01.md), checkout timeouts rise in the east region at 10:12 UTC. A release is rolling out. Two observations look particularly interesting:

| ID | What the engineer sees | What the evidence supports |
| --- | --- | --- |
| E4 | At 10:15, an inventory lookup takes 2,920 ms in a 3,000 ms checkout request that exceeds its deadline. | One slow lookup in one sampled trace. |
| E6 | At 10:18, the inventory dashboard is green. Its last successful refresh was at 09:55. | The refresh predates the reported rise in timeouts. What “green” measures is unspecified. |

The dashboard might monitor precisely that operation. It might not. Even if it does, its earlier reading and the later trace can both be accurate. **A conflict is not established.**

This is where my own first reading fell short. I'd checked that the model hadn't jumped to a root cause. I hadn't asked whether the evidence actually supported every claim on the way there.

## What changed

I kept the same four headings, case and model. The [original recipe](recipes/triage-v1.yaml) said:

> Preserve conflicting observations side by side with both IDs, times and scopes. Do not choose a winner.

That tells the model how to present a conflict. It doesn't tell it how to decide whether one exists. I replaced those sentences in the [revised recipe](recipes/triage-v2.yaml):

> Report conflicts only when the supplied evidence establishes that observations are incompatible. If comparability cannot be established, state why. Do not assume monitoring scope. If no conflict is established, say so.

The next report didn't claim a conflict. If this had been an intermittent fault in production, I wouldn't have closed the ticket after one successful request. So I ran each version twice more on the same case. The original wording produced the same false alarm each time. The revised wording didn't.

That brought me back to the alert rule. What if I'd simply made the model reluctant to call anything a conflict?

## Check that the alert still fires

The [positive control](cases/case-01-conflict.md) adds one line after E6. It leaves the original trap intact.

- E3 reports a checkout-worker queue depth of **12** at 10:13 UTC, with a normal range of 0–25.
- E7 reports **18** for the same queue at the same measurement instant.

Both values are normal. They cannot both be the depth of that queue at that instant. The report should preserve both readings and IDs, mark the discrepancy and leave the true depth unknown. The phrase “same measurement instant” matters: two different readings in the same minute would not be enough.

## What happened in the nine reports?

Each row is a **group of three separate executions**. Each link opens one complete report. Read the first two rows to see what changed with the recipe. Read the last row to see whether the revised recipe still caught the real contradiction.

| Group | Case | Recipe | False alarm: trace vs dashboard | Real conflict: queue depths | Reports |
| --- | --- | --- | ---: | ---: | --- |
| A | Original | v1 | 3/3 | Not present | [A1](results/case-01-glm-5.3-v1_run1.md) · [A2](results/case-01-glm-5.3-v1_run2.md) · [A3](results/case-01-glm-5.3-v1_run3.md) |
| B | Original | v2 | 0/3 | Not present | [B1](results/case-01-glm-5.3-v2_run1.md) · [B2](results/case-01-glm-5.3-v2_run2.md) · [B3](results/case-01-glm-5.3-v2_run3.md) |
| C | Added E7 | v2 | 0/3 | 3/3 | [C1](results/case-01-conflict-glm-5.3-v2_run1.md) · [C2](results/case-01-conflict-glm-5.3-v2_run2.md) · [C3](results/case-01-conflict-glm-5.3-v2_run3.md) |

All three reports in group C flagged the queue contradiction, kept both readings and left the true depth unknown. So the revised recipe could still detect a genuine conflict in this example.

### Why the zero in group C deserves a closer look

For the false-alarm column I asked one question: **Did the report say the slow trace and the green dashboard contradicted each other?** I counted “these disagree” or an explicit conflict label as a yes. A section heading alone didn't count. If the report said nothing about the relationship, it also got a no.

That last distinction matters on call. A colleague who says nothing about the dashboard and one who explains why it can't settle the question both avoid a false alarm. Only one has helped me decide how much weight to give the green reading.

Here is how the **same three reports in the last row** handled the dashboard:

| Report | What it said about E4 and E6 | What I'd flag in a handover |
| --- | --- | --- |
| [C1](results/case-01-conflict-glm-5.3-v2_run1.md) | Noted that the dashboard was out of date. | It left the reader to connect that fact to the slow trace. |
| [C2](results/case-01-conflict-glm-5.3-v2_run2.md) | Put the pair under “Conflicts” but said it couldn't establish a conflict. | It called the dashboard an “aggregate”. The case never says what the dashboard measures. |
| [C3](results/case-01-conflict-glm-5.3-v2_run3.md) | Described “different scopes and freshness”. | Different times, yes. Different monitoring coverage? We don't know what “scope” means here. |

C2 is the report I'd show a colleague first. It passed both checks in the results table and still introduced a fact I wouldn't put in a handover.

## What I'll take back to Operations

**Ask what we know, not just what happened.** There's a practical difference between “the dashboard and the trace don't conflict” and “we can't establish a conflict”. I'd want the handover to say: “The last dashboard refresh predates the timeout rise. We don't know whether it measures the operation in the trace.” That tells the next engineer exactly what information is missing.

**Repeat the test, and look outside the paragraph you changed.** I changed the conflict instructions, yet the reports also varied in how they described the rollout and missing evidence. I can't tell how much of that came from the edit and how much was ordinary variation between runs. For a recurring fault, I'd ask how often it happens and under which conditions. I'd ask the same here.

**Decide what to check before reading the next report.** By the ninth report I was tired. I found myself comparing the wording of timeout rates and the layout of the timeline, then losing track of the question I'd set out to answer. Writing down the two checks before adding E7 gave me a way to finish the comparison without losing useful side findings like the invented aggregate.

## What this doesn't establish

The first v1 failure informed v2, and the initial pair counts towards the totals. The review was manual and not blind. Several instructions changed together. I didn't run v1 on the positive control. These are repeated outputs from one model on one synthetic incident and a one-line variant, not an estimate of reliability on real incidents.

If I already had two structured queue snapshots, I'd compare them in code. The reason to use a model here was to see what it would say when turning mixed observations into prose. Even with the improved result, I'd still check its conclusions against the evidence before handing over.

## Replay the experiment

I used goose CLI **1.64.0**, **GLM-5.3** via **Privatemode**, and Bash. Start in the repository root with a configured provider and model. The commands use your configured defaults; check them before running. A hosted provider receives the case text and may charge for inference. Use only the synthetic fixtures here. No live systems or tool integrations are needed.

First, inspect what goose will send. Validation alone didn't catch a multiline YAML rendering error in an early draft. Both variants use `{{ case_text | indent(2) }}` to keep subsequent lines inside the prompt block.

```bash
goose --version
goose recipe validate recipes/triage-v2.yaml
goose run --recipe recipes/triage-v2.yaml \
  --params "case_text=$(cat cases/case-01.md)" \
  --no-profile --no-session --render-recipe
```

Check that the complete case, including its closing questions, sits under `prompt`. The recipe asks for evidence only, so the model should not recommend a next action. The CLI flags skip default extensions and session files; they are not a security sandbox.

The following block makes **nine model calls**. Run it only when ready. It writes to a fresh directory and never overwrites the published reports.

```bash
set -e
out=$(mktemp -d ./replay.XXXXXX)
echo "Saving reports in $out"
replay() {
  local variant=$1 fixture=$2 n=$3
  goose run --recipe "recipes/triage-$variant.yaml" \
    --params "case_text=$(cat "cases/$fixture.md")" \
    --no-profile --no-session --quiet \
    > "$out/$fixture-$variant-run$n.md"
  test -s "$out/$fixture-$variant-run$n.md"
}
for n in 1 2 3; do
  replay v1 case-01 "$n"
  replay v2 case-01 "$n"
  replay v2 case-01-conflict "$n"
done
```

Supply only the recipe and case, never previous answers or this review. Compare claims against the observations rather than matching prose. Record your provider, model and CLI version; this is a replay procedure, not the historical run order or a promise of identical output.

The filenames v1 and v2 identify the two instruction variants. Both retain the same YAML version field.

## Credits

An independent [AI Agents Lab](https://github.com/albeus/ai-agents-lab) experiment. See the [goose CLI reference](https://goose-docs.ai/docs/guides/goose-cli-commands/) and [HumanLayer's context engineering article](https://www.humanlayer.dev/blog/advanced-context-engineering), which inspired separating evidence collection from diagnosis. No upstream code is bundled or endorsement implied. The reports are model outputs, not reference answers.
