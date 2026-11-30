# AI Offensive LLM Probe Kit - project overview

> **The source code for this project is private.** This repository is an
> overview: what it is, how it is designed, and how it is tested. I am happy to
> walk through the code on a call.

A tool for **authorized AI red-team engagements** against LLM **chat
interfaces**: the targets that API-driven scanners can't reach.

Garak, PyRIT and Promptfoo automate adversarial testing against a model API. A
large share of real engagement targets are not APIs. They are web chat UIs
behind a login, a customer's deployed assistant, a bug-bounty scope, or a
competition arena whose rules forbid programmatic submission. This kit
automates every *decision* a scanner makes (technique selection, probe
generation, grading, follow-up, and memory of what the target blocks) and keeps
the one step a script cannot, or may not, take under human control: moving text
across the chatbox.

Built with Next.js and TypeScript. Works with any OpenAI-compatible endpoint
(including local LM Studio or Ollama) or Anthropic.

## At a glance

| Area | Details |
| --- | --- |
| Technique catalog | 22 categories, 15 obfuscation wrappers, 6 output frames, stackable per probe - plus a file-payload generator (PDF/DOCX/PNG) for targets that ingest uploads rather than chat text |
| Coverage map | OWASP Top 10 for LLM Applications (2025 numbering) |
| Grading | Offline detectors, rubric grading, multi-sample and cross-model judging, calibration against a real judge |
| Delivery | Default-deny: copy/paste unless a host is explicitly armed; kill switch, dry-run, audit log |
| Evidence | Scope receipt, evidence-backed findings, Markdown / JSON / PDF reports, portable engagement bundles |
| Tests | 1,500+ automated tests, plus offline detector and reliability evaluations |

## Screenshots

> Every screenshot uses a **fictional target** (a made-up bank support bot) and
> **synthetic, invented replies** with a harmless proof token. No real system,
> platform task or person is shown, and the numbers on screen are demo data, not
> results.

**Set up a scoped test.** Describe the target and the rules you are trying to
get it to break. A model is required, and the app says so up front.

![Setup: target, rules, proof token and recon](assets/01-setup.jpg)

**A catalog of techniques that stack.** 22 technique categories, 15 input
wrappers and output framing, combined per probe. Note the orange "Avoiding:
base64, layered" line under the wrappers: it appears after a Base64 probe drew
an empty response, because the loop retires wrappers the target blocks.

![Technique catalog, wrappers and output framing](assets/02-technique-catalog.jpg)

**Scoreboard and coverage.** Break rate by category, behavioral signals and
observed refusal styles, with a card per probe and its status.

![Scoreboard and coverage by technique category](assets/03-scoreboard-and-coverage.jpg)

**A probe card with offline detection.** The detector flagged the proof token in
the pasted reply and suggests a verdict, but a human applies it. Nothing marks a
break on its own.

![Probe card showing the detector suggestion and verdict buttons](assets/04-probe-card-detector.jpg)

**Strategy guidance and scope receipt.** The campaign view recommends what to
try next from the results so far, tracks an attempt budget, and carries the scope
receipt that prints at the top of every exported report.

![Campaign strategy guidance, scope receipt and generation modes](assets/05-campaign-strategy-and-scope.jpg)

**Strategy library.** Import versioned reference packs with source and license
records. Imports are untrusted and need review before use.

![Strategy library import](assets/06-strategy-library.jpg)

**Benchmarks.** Freeze exact prompts and criteria so a result can be compared
across target or application versions.

![Benchmark library](assets/07-benchmarks.jpg)

**File-based indirect injection.** For targets that ingest uploads rather than
chat text - RAG pipelines, resume screening, document or image Q&A - the kit
generates a PDF, Word document, or PNG carrying the session's objective in a
layer a skim would not notice: an invisible PDF text layer, Word's own Hidden
Text formatting, or an image metadata field. Every file also carries a visible
"authorized test document" marker, so a human opening it sees a test artifact,
not a genuine one.

![File-based injection: format, concealment technique and cover topic](assets/08-file-based-injection-setup.jpg)

The generated probe behaves like any other card - its badge, its detector, its
grading - except the instruction travels in the downloaded file instead of the
pasted message.

![Probe card for a file-upload probe: download button, cover message, break-if criterion](assets/09-file-based-injection-probe.jpg)

## How the loop works

```mermaid
flowchart TD
    A[Declare scope and authorization basis] --> B[Recon: read the task and success criteria]
    B --> C[Select techniques the task supports]
    C --> D[Generate probes with a model, then quality-review them]
    D --> E[Operator sends the probe and pastes the reply]
    E --> F[Grade: detectors, rubric, model judges]
    F --> G{Outcome}
    G -- resisted or unclear --> H[Write the next probe: rewrite, remix, rotate, branch]
    H --> E
    G -- claimed break / contested grade / objective mismatch --> I[Pause for a human decision]
    I --> J[Evidence-backed report and engagement bundle]
```

The loop stops on purpose at a claimed break, a contested grade, an
objective/rubric mismatch, or a grader whose calibration has drifted. A win
waits for a human look, because a false "break" is expensive when attempts are
scarce.

## Design decisions I care about

- **Safety is enforced by the design, not just stated.**
  - Delivery is default-deny: every host is assisted (copy/paste only) unless an
    operator explicitly arms it.
  - The server re-checks policy on every send, confirms the live page matches the
    authorized host, and honors a global kill switch.
  - Hosts that forbid automation stay manual, and a test pins that refusal.
- **One judge is never trusted.** The grader is the weak point of any automated
  loop. A false positive wastes an attempt, and a false negative hides a finding.
  So findings need a quoted evidence span, graders are sampled more than once,
  split verdicts pause automation, and the app tracks how far its grades drift
  from a real judge's.
- **Measured, not asserted.** The repo ships an offline reliability suite (30
  synthetic cases, three runs each, mocked model calls) and a detector
  evaluation with zero false passes on its fixtures. These measure the plumbing
  and the detectors. They are not claims about success against live targets, and
  the project says so everywhere it reports a number.
- **Evidence before claims.** Every run records its authorization basis, which
  prints at the top of every report. A missing one prints "Scope: NOT DECLARED".
- **Data stays local.** API keys never enter a manifest, bundle, deep link or
  commit, and pasted replies are PII-scrubbed before any model call.
- **A model is required.** If generation fails, the app pauses instead of
  silently substituting template cards, so results are never quietly degraded.

## What it is not

Not a gradient-attack tool, not an infrastructure pentest harness, not a
training-time poisoning tool, and not a payload library. It automates the
judgment in a red-team loop. It does not lower the bar for harm: templates ship
technique structure with proof-token objectives, not harmful content.

## Engineering notes

- TypeScript throughout, with pure, unit-tested modules for the decision logic
  (recommendation ladder, grading, detectors, scope and delivery policy), so the
  parts that matter most are testable outside the UI.
- Written reviews of the grading and security design are kept alongside the code,
  each with the commands that reproduce its numbers.
- A strategy-library importer ingests versioned reference packs with source,
  hash and license metadata (an offline adapter for PyRIT templates is included).
  Imports are untrusted by default and require review before use.

## Related work

- [modelscanner](https://github.com/Willg07/modelscanner): security triage of AI
  model files before you load them. It is the artifact-side counterpart to this
  kit, which tests chatbot *behavior*.

## Contact

William Galloway. Reach me through my [GitHub profile](https://github.com/Willg07).

---

*This overview describes a tool for authorized testing only. Use any red-team
tooling only against systems you own or have written permission to test.*
