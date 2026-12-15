---
layout: post
title: "Using AI in Software Engineering: The Fundamentals Still Apply"
description: "Small PRs, clear tickets, RFCs before code, human review, approval tiers, grounding, a shared source of truth and continuous security review: the habits that made software teams succeed matter more with coding agents, not less."
date: 2026-12-15 10:30:00 -0500
image: '/images/ai-software-engineering-fundamentals.svg'
image_caption: 'The engineering loop is unchanged; agents only change who does the typing'
tags: [AI, Fundamentals, Leadership]
---

Coding agents make writing code cheap. They do not make a wrong change cheap to find, review, approve, ship or undo. Everything we learned over decades of building software exists to control those costs, and none of it has expired.

This article is my working set of rules for using AI in a software organization. Almost every one is an old lesson with a new reason behind it: when output is nearly free, **the scarce resources are human attention, shared understanding and trust**. Every practice below protects one of those three.

---

## 1. Old Lesson, New Reason

| Lesson we already knew | Why it matters more with agents |
|---|---|
| Small commits and PRs | Agents can produce 5,000 lines in minutes. No human can review that, and review is the control. |
| Docs and architecture kept apart from code | The people who must comment (product, security, legal) do not work in a git repo. |
| Readable, self-documenting code | The next reader may be a person, an agent, an auditor, or a courtroom investigator. All of them judge you by what the code looks like. |
| Plan before building | Execution is so fast that a bad plan costs a whole sprint's output before anyone notices. A product change midstream is just as costly: finished work is thrown out or goes stale, and the rework snowballs at the speed of AI. |
| Clear tickets with a definition of done | An agent will do exactly what is written, including the wrong thing. |
| Human review | Agents and agentic reviewers can share the same blind spot. |
| Clear PR descriptions | A confident description can describe what the code was meant to do, not what it does. Proof beats prose. |
| Security review as routine | More code, shipped faster, means a bigger attack surface per week. |
| Monitor deploys and fix production issues | Code ships faster, so regressions arrive faster. Detection and fixes have to keep pace, with a human still approving. |
| One source of truth | Many agents asking different places give many different answers. |

---

## 2. Planning Is the New Bottleneck

When implementation takes hours instead of weeks, the expensive part moves earlier. **Good use cases and an RFC, circulated well before work starts, are now critical to success.**

* **Write the RFC first.** Problem, options considered, chosen approach, risks, rollout and rollback.
* **Circulate it early to the people who can say no:** security, legal, compliance, SRE, product, and the teams whose systems you will touch. A comment at the RFC stage costs minutes. The same comment after an agent has built the feature costs a rewrite.
* **Write use cases in plain language,** including the failure cases. "What happens when the payment is declined?" is the sentence agents skip unless someone wrote it down.
* **Agree on done** before anyone, human or agent, opens an editor.
* **Treat a midstream product change as a restart, not a tweak.** Agents build against the plan as written, so every change after work begins leaves finished work thrown out or out of date, and the stale code keeps spawning rework at the speed of AI.
  * **Settle scope with product before building.**
  * **When it must change, pause the work.** Stop the agents and the in-flight tickets.
  * **Update the RFC first.**
  * **Reconcile everything else to the changed RFC:** every remaining ticket and agent context (instruction files, linked attachments, grounding sources).
  * **Resume only when they all agree.** An agent that keeps running against the old plan is generating the rework you are trying to avoid.

### Keep documents and code in different places

**Only code lives in the repository.** Architecture notes, RFCs, runbooks and decisions belong in Notion or a similar tool where non-technical colleagues can comment, suggest and approve without a pull request.

Why this matters:

* A legal or security reviewer can read and comment in a document tool. A markdown file in a repo effectively excludes them.
* **Anyone can find it.** Documents in a tool like Notion are searchable by non-technical colleagues and by the tool's built-in AI assistant or bot, so product, support, sales and compliance can look things up as part of their own research instead of asking an engineer or never finding out. Knowledge buried in a repo is invisible to them.
* Markdown files in a repo drift. They are not run, not tested, and nothing fails when they go stale.
* Documents need owners, review dates and permissions. Repos do not offer those naturally.

Exceptions such as `CLAUDE.md` or `AGENTS.md`. Keep it **short and treat it as code**: reviewed in pull requests, owned by someone, and pointing to the real documents instead of copying them. Section 5 explains why that file deserves more scrutiny than it usually gets.

---

## 3. Tickets: Two Audiences, Two Places

A ticket has to be understood by people first.

* **Description: Background and Acceptance Criteria only.** Background says why the work exists. Acceptance criteria say what done looks like, as checkable statements. A new teammate, a product manager or an auditor should understand it in a minute.
* **Agent instructions go in an attachment,** linked from the ticket. They can be long and detailed: files to look at, patterns to follow, commands to run, edge cases, what not to touch. They must not clutter the human text.
* **Size it so the pull request is around 500 lines of code,** roughly. If the honest estimate is larger, split the ticket. A ticket that cannot fit a reviewable PR is really an epic.
* **Deliverables must be explicit:** the code change, the tests, the migration, the dashboard or alert, the flag that will gate it.

```
┌────────────────────────────────────────────────────────────────────────┐
│ TICKET (what humans read)                                              │
├────────────────────────────────────────────────────────────────────────┤
│ Background    Why this exists, in 3 to 5 sentences                     │
│ Acceptance    - Checkable statement 1                                  │
│ criteria      - Checkable statement 2                                  │
│ Risk tier     AI alone | One human | Two humans (one manager+)         │
│ Size          Target PR of ~500 lines or fewer                         │
├────────────────────────────────────────────────────────────────────────┤
│ ATTACHMENT (what the agent reads, linked, never pasted in)             │
├────────────────────────────────────────────────────────────────────────┤
│ Files and modules to start from        Patterns and examples to copy   │
│ Commands to build, test and lint       Known traps and things to avoid │
│ Links to the RFC and grounding sources Out-of-scope list               │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 4. Decide Who May Approve: Three Tiers

Every ticket should say, up front, how much autonomy the change gets. Deciding this at ticket time is better than debating it in review.

| Tier | Typical changes | Approval |
|---|---|---|
| **1. AI can do it alone** | Basic, reversible changes outside legal and compliance scope: refactors with tests, docs-in-code fixes, dependency bumps with green CI, internal tooling | Automated checks. A human spot-checks a sample. |
| **2. One human approval** | Ordinary feature and bug work in product code | One qualified human reviewer |
| **3. Two approvals, one at principal or manager level** | Anything that can create legal or regulatory trouble: money movement, authentication and authorization, personal data handling, audit logs, compliance controls, production infrastructure permissions | Two humans, one of them senior. Agents may draft, never approve. |

Tier 3 is where "the agent did it" is not a defense. Someone with authority must have looked and put their name to the change.

---

## 5. Small Changes and Real Human Review

### Small commits still win

Small commits and PRs bring the same benefits they always did: **more velocity, fewer errors, and a simpler review loop for humans and bots alike.** A 300-line diff can be read in one sitting. A 5,000-line diff gets skimmed, and a skimmed review is no review. Agents tempt us toward the big diff because generating it is effortless. Resist that, because the reviewer's time is the constraint, not the generator's.

### A bug in the prompt, not the model

I have seen this go wrong a few times. A repository rule in the agent instruction file allowed both the coding agent and the agentic reviewers to wave through an **endpoint that returned an error in a case that should have been a success.** Nobody was careless. The rule effectively told the reviewers that this behavior was acceptable, so every automated check passed, and only a human reading the change noticed.

The lessons:

* **Instruction files are code.** A bad rule can disable your safety net. Review, test and own them like production code.
* **Agent reviewers that share the author's instructions share its blind spots.** Use independent reviewers: different instructions, a different model, or deterministic tests.
* **Test behavior, not appearance.** Contract tests and acceptance tests written from the ticket's criteria catch "wrong status code" even when every reviewer agrees.
* **Human review stays on the critical path.** A human reading the diff against the acceptance criteria is the control that does not share the agent's prompt.

---

## 6. The PR Description Is the Proof

With agents writing the code, the description is where a reviewer decides, in minutes, whether the change does what the ticket asked. Agent-written descriptions tend to be long, confident and unchecked, and they often describe what the code was *meant* to do rather than what it does. Reviewers skim them, and the description stops being a control.

Rules for a description that works:

* **Keep it to a few bullets.** What changed, which ticket, the risk, and how to roll back. If it needs more, the PR is too big (see section 5).
* **A human writes it, or at least verifies it.** An agent may draft it. The author reads every line and stands behind it. If the author cannot explain a bullet, the change is not ready for review.
* **Match the ticket's acceptance criteria.** One line per criterion, each with its proof. A criterion with no proof is not done, and a change that maps to no criterion is scope creep the reviewer should question.
* **Show proof, not claims.** "Tested manually" is a claim. Proof is something the reviewer can look at without trusting the author or the agent.

| Kind of change | Proof to attach |
|---|---|
| UI | Screenshots or a short screen recording, including error and empty states |
| API | Output of a Bruno or Postman collection run, or `curl` request and response pairs, including the failure cases (declined payment, invalid input, unauthorized caller) |
| Business logic | Test run output, with the new tests named and mapped to the criteria they cover |
| Data migration | A dry-run output and row counts before and after |
| Performance | A before and after benchmark on the same data |
| Infrastructure | The plan output, and a link to the staging deploy |

Redact secrets and personal data from screenshots, responses and logs before attaching them, the same rule as for anything that enters a prompt.

A description that fits on one screen:

```
## What
- Declined card payments now return 402 with a retryable error code

## Ticket
PAY-1234

## Acceptance criteria and proof
- [x] Declined card returns 402 and `card_declined`  -> Bruno run output below
- [x] Customer sees "Card declined, try another card" -> screenshot below
- [x] No ledger entry is created for a declined payment
      -> `test_declined_payment_creates_no_ledger_entry`, output below

## Risk and rollback
- Low. Behind the `declined_payment_v2` flag; turn the flag off to roll back.
```

How reviewers use it:

* **Read the description and proof first, then the code.** Check that each criterion has matching evidence before looking at the diff.
* **Spot-check the proof on higher tiers.** For Tier 3 changes, the reviewer reruns at least one proof (a request, a test) instead of trusting a pasted screenshot.
* **Enforce the shape mechanically.** A PR template with the criteria checklist, and a CI check that every criterion links to proof, keeps "no proof, no review" from depending on anyone's memory.

---

## 7. Readable Code Matters More, and It Is Cheaper

Self-documenting code is the documentation that cannot go stale, and agents depend on it: a descriptive function name is context they actually read. **Naming and organization matter more than ever**, and are easier than ever to fix, because AI makes large renames and reorganizations cheap and low-risk when tests exist.

> Code in regulated environments can be read by external parties: auditors, regulators and investigators, and in a court case it can be read out as evidence.

Code in regulated environments has readers outside your company, and you do not choose them. **Auditors, regulators and, after an incident, investigators can read it**, and in a dispute or court case it can be read out as evidence. If it looks careless or negligent (misleading names, dead code, unexplained special cases, money handled sloppily), that impression costs you at audit time and can damage your reputation if the matter goes further. Code that is clear and deliberate is evidence of a team that took care. AI-generated code is held to the same standard, and "the model wrote it" is not a defense: the team that merged it owns it.

> If the code looks careless or negligent, it can cost you at audit time and damage your reputation if the matter goes further.

Practical habits:

* Names say what a thing means in the domain (`settlePayment`, not `processData`).
* One module, one responsibility, grouped by feature rather than by file type.
* **Fewer comments, written by humans.** Agents tend to narrate every line, and that has a real cost:
  * Comments that restate the code add nothing a good name does not already say, and they cost tokens every time an agent reads the file.
  * For languages that provide typing don't double that up in the comments, unless one of the types really needs an explanation.
  * Every behavior change then also edits the surrounding comments, so each diff grows and reviewers wade through prose.
  * Comments drift out of date and start to mislead, which is worse than no comment.
  * Keep a comment only when it explains **why** (a business rule, a regulatory constraint, a non-obvious trade-off). Make it terse and to the point, and have a human write it.
  * Put this in the agent instruction file: "Do not add or rewrite comments unless asked. Prefer clear names over explanatory comments."
* Ask the agent to propose renames and cleanups as their own small PRs, separate from behavior changes, so they stay reviewable.

---

## 8. Platform: Harness, Private Models, Shared Truth, Grounding

### A common agentic harness

If every developer picks a different agent setup, policy and security become guesswork. Build a **common harness** with shared configuration, policy and logging. One option is [Omnigent](https://www.databricks.com/blog/introducing-omnigent-meta-harness-combine-control-and-share-your-agents), an open-source meta-harness from Databricks (Apache 2.0) that sits above coding agents such as Claude Code and Codex, so teams can swap agents, enforce policies and share sessions. Its own documentation labels it early (alpha or beta), so pilot it before standardizing.

### Keep inference private

Security teams should insist on models running inside the company's own cloud boundary, such as **Amazon Bedrock** or **Databricks**. Read the retention terms, because they are not identical. AWS documents that Bedrock does not store prompts and outputs or use them to train models. Databricks' Foundation Model APIs documentation says inputs and outputs may be temporarily stored to detect abuse. Both can satisfy a security review, but only if someone has read and accepted the specific terms.

### One shared source of truth for agents

Agents and people should consult the same gold source, not scattered copies. Provide company tooling that lets agents read:

* the **product specification** and approved RFCs,
* **team documentation** and runbooks,
* **live system state**: service catalog, deploy status, feature flags, incident status.

If one agent reads last quarter's spec while another reads this week's, you get conflicting code that each passes review in isolation.

### Grounding where "generally correct" is wrong

Some answers are only right when tied to a specific document. Platform engineering is the clearest case: **the official Terraform way of doing something and the company's own internal module can differ substantially.** An ungrounded model will confidently produce the public example, which compiles and violates your standards.

* Use **grounding tools** that retrieve from authoritative sources, such as the company module registry, internal docs and the provider documentation for the exact version in use. The Model Context Protocol is the common way to connect these; HashiCorp's [Terraform MCP server](https://www.hashicorp.com/en/blog/terraform-mcp-server-is-now-generally-available) is an example for registry and provider information.
* Require the agent to **cite the document** it used, so a reviewer can check.
* Treat "no source found" as a stop sign, not a prompt to guess.
* Remember that such servers can expose real workspace data. HashiCorp itself warns against using its server with untrusted clients or models.

---

## 9. Security Review Belongs in CI, Not on a Calendar

A quarterly security exercise is too slow for a team that ships agent-written changes daily. Make **threat and attack-vector review a continuous, agent-assisted part of the CI/CD pipeline.**

* On every change, run agentic reviews that look for the new attack paths it introduces: injection, broken access control, secrets, unsafe dependencies, data exposure.
* Run broader threat-model sweeps on a schedule too, but as a supplement.
* **Route every report to the owning team.** An unowned finding is ignored.
* **Each finding gets one of two outcomes:** fix it, or document how it is mitigated for now, with an owner and an expiry date. "Seen and ignored" is not an outcome.
* Track time-to-fix and the count of expired mitigations on a dashboard that leadership sees.

---

## 10. Close the Loop: Watch the Deploy, Fix What Breaks

Shipping is not the end of the loop. If agents write and merge code at AI speed, production feedback has to come back at the same speed, or the error tracker fills up and on-call pays for it. The goal is concrete: **an issue list that stays empty and an on-call rotation that stays quiet**, with a human reviewing every change that gets there. AI speed, human judgment.

### Watch every deploy automatically

* **Make every deploy attributable.** Tag each release in your error tracker and link its commits, so a new error points at the change that caused it. Sentry's releases, suspect commits and regression detection do this: an issue that returns after being resolved is reopened and tied to the release that brought it back.
* **Ship progressively.** Canary or ramp behind feature flags, so a bad change reaches a small slice of traffic first.
* **Gate the ramp on health, deterministically.** Compare error rate, latency and a business metric (for us, payment success rate) against the baseline. If the gate trips, the pipeline halts or rolls back by rule. An agent can *propose* a rollback and explain why, but the safety net must not depend on a model's mood.
* **Have an agent watch and summarize.** During the ramp it reads the signals, correlates new errors to the diff, and posts a short status to the deploy channel. If something is off it pages a human with the evidence attached, not a bare alert.

### Fix issues automatically, then review them

```
┌────────────────────────────────────────────────────────────────────────┐
│  New issue in the error tracker                                        │
│        │                                                               │
│        ▼                                                               │
│  Triage agent: group duplicates, score severity, find the owner and    │
│  the suspect commit, check whether it is a regression of this release  │
│        │                                                               │
│        ▼                                                               │
│  Fix agent: reproduce from stack trace, breadcrumbs and release code,  │
│  write a FAILING test first, then a small fix, then open a draft PR    │
│        │                                                               │
│        ▼                                                               │
│  CI + security review  ──►  human review (tier from section 4)         │
│        │                                                               │
│        ▼                                                               │
│  Merge ──► deploy watch ──► issue resolves, and stays resolved         │
└────────────────────────────────────────────────────────────────────────┘
```

Sentry's Seer (the "issue fix" feature) is one example of this shape: it runs root-cause analysis on an issue using Sentry's own telemetry, and can open a pull request in a connected repository. Sentry's own guidance is that it stops at a drafted PR and never merges. Treat vendor accuracy claims as claims and measure them on your own issues. You can also hand the analysis to a coding agent running in your own harness (section 8), which is often the better choice when the fix needs company-specific context.

The rules that keep this safe:

* **Same tiers as every other change.** An auto-fix for a typo in an internal tool can sit in Tier 1. A fix touching money movement, authentication or personal data is Tier 3: the agent drafts, two humans approve, one of them senior. Being an incident does not lower the bar.
* **Never "fix" by silencing.** An empty issue list is worthless if the agent got there by swallowing exceptions, adding a blanket `try/except`, or muting the issue. Require a root cause, a failing-then-passing test, and a PR description that explains why the error happened. Reviewers should reject any fix that hides a symptom.
* **One issue, one small PR.** The size rule from section 5 still applies. Cap open auto-fix PRs and retry attempts so a noisy release does not flood reviewers.
* **Noise gets the same two outcomes as security findings.** Fix it, or downgrade or ignore it with a written reason, an owner and an expiry date. Permanent ignore rules are how issue lists rot.
* **Treat error events as untrusted input.** Exception messages, request bodies and user-supplied strings in breadcrumbs can contain instructions aimed at your agent, and events can contain personal data. Scrub sensitive fields before they reach a model, and do not give the fix agent standing production credentials. The [lethal trifecta](/blog/lethal-trifecta-ai-agent-security/) applies directly: an agent that reads untrusted events, can see private data and can push changes needs a human gate.

### What a quiet on-call looks like

* **Page only for user-impacting problems.** Everything else becomes a ticket or a draft PR handled in working hours.
* **Hand the human a prepared case.** When a page does fire, the responder gets what changed, the suspect commit, the proposed fix PR and the rollback command in one message, not a blank alert.
* **Keep humans in the rotation.** Section 12's point about keeping humans learning applies: on-call is where engineers see how the system really fails.
* **Measure the outcome, not the activity.** Track time from first event to opened PR, time to resolution, fix-PR acceptance rate, regressions and pages per week. "Issues closed by the agent" rewards exactly the silencing behavior you are trying to prevent.

---

## 11. Governance: Provenance, Supply Chain, and Data

### Provenance and audit trail for agent actions

When an agent changes something, you need to answer later: *which agent did this, on whose request, under what instructions, and who approved it?* You will be asked in incident reviews, audits and legal discovery, and you cannot reconstruct it afterwards.

* **Record it with the change.** For every agent-assisted commit and PR, capture the harness and model used (with versions), the ticket and instructions it was given, the tools it called, the person who requested it, and the approvers and their tier. Commit trailers and PR metadata work well, for example `Ticket:`, `Agent:` and `Approved-by:`.
* **Log actions beyond code.** Tickets edited, commands run, data read, environments touched and deploys triggered should go to an append-only log, not just the final diff.
* **Give agents their own identities.** A scoped service account per agent or harness makes every action attributable. Shared human credentials make the trail useless.
* **Keep the log safe to keep.** Apply data classification (below) to it: no secrets and no raw personal data in audit records, and a retention period you can defend.
* **Use it to improve, too.** The same records show which agents, models and instructions produce changes that get rejected or reverted.

### Dependency and supply-chain checks

Models sometimes suggest packages that do not exist, or names that are one character away from a real one. Attackers can register those names, an attack sometimes called slopsquatting. An agent that installs what it was told to import has just taken a stranger's code into your build.

* **Make every new dependency an explicit review item.** Verify it exists, who publishes it, how old and maintained it is, and what its license is.
* **Pin and lock.** Use lockfiles and pinned versions, and install from an internal registry or mirror with an allowlist rather than straight from the public internet.
* **Scan continuously.** Vulnerability and malicious-package scanning in CI, and an SBOM for what you ship.
* **Sandbox installs.** Run agent-driven installs in a sandbox without production credentials, since install scripts execute code.
* **Count tools as supply chain too.** MCP servers, agent skills and plugins run with the agent's permissions. Review and pin them like any other dependency.

### Data classification

Decide which data may enter a prompt, which model and region may see it, and how long anything is kept. Then **enforce it technically**, with redaction, scoped access and blocked fields, not with a policy memo that nobody reads at 2 a.m.

* **Classify.** For example: public, internal, confidential, and regulated (personal data, card data, financial records). Each class gets rules for prompts, logs, retention and which models may process it.
* **Every dataset has an owner and permitted purposes.** Who owns this data, and what was it collected for? Data gathered for one product may not legally or contractually be used to inform actions in another. Privacy law and customer contracts often limit data to the purpose it was collected for, and legal decides what is allowed, not engineering.
* **Watch for silent blending.** Agents make it easy to cross product lines without noticing: a shared retrieval index, a shared memory store, or a tool with broad database access can let an agent in the cards product learn from lending data. Scope agent access **per product**, keep separate indexes and memory per product, and tag data with its owner and allowed purposes in the catalog so retrieval can enforce them.
* **Log what the agent read.** If you cannot say which data informed an action, you cannot show it was allowed.

---

## 12. Keep Humans Learning

If juniors only approve agent diffs, they stop learning, and in a few years nobody can review the agent's work or debug the system when the agent cannot. Judgment comes from understanding, and understanding has to be practiced on purpose.

* **Pair.** Two people on a problem, or a person driving while an agent assists and the person explains each decision. Do not let pairing become "watching the agent."
* **Run technology deep dives.** How does Redis actually work: persistence, eviction, replication? How does Temporal work: durable execution, event history, deterministic replay? Go lower too: thread safety, memory models and transaction isolation (the [first Polyglot Fintech article](/blog/polyglot-fintech-part-1-threading-concurrency/) is one example). Short regular sessions beat an occasional big one.
* **Learn the product and the user.** Customer-call highlights, support tickets, usage data and user research summaries are as important as technical depth. People who understand the user catch the plausible-but-wrong change an agent cannot.
* **Make learning visible in review.** Ask the author to explain a change in their own words. Have reviewers state what they checked, not just "LGTM".
* **Rotate people through design and on-call.** On-call is where engineers see how the system really fails. Section 10 covers how to keep it quiet without removing humans from it.
* **Protect the time.** Put learning time in the plan. If it only happens when the sprint has slack, it will not happen.
* **Use the agent as a teacher, not only a typist.** Ask it to explain a diff, walk through a design, or quiz you, and verify what it says against the docs.

---

## 13. Cost: FinOps for Services and for Agents

When code is nearly free to write, cost does not disappear. It moves. There are two bills, and each needs an owner, a budget and a dashboard:

1. **What your services cost to run**: compute, storage, data transfer, managed services, and any model calls inside the product.
2. **What your engineering costs in tokens**: the agents that write, review, triage and fix.

### Know what your services cost

* **Tag everything.** Every resource carries its team, service, environment and product, so a bill can be traced to an owner. Untagged spend is nobody's problem.
* **Track unit economics.** Cost per transaction, per customer or per request tells you more than a monthly total. If you embed a model in the product, include cost per model call.
* **Budgets and anomaly alerts per team.** Review the top cost drivers monthly. Alert before the end of the month, not after.
* **Compute:** right-size instances, autoscale, scale non-production to zero or schedule it off outside working hours, and use commitments or spot capacity for steady or interruptible workloads. Architecture choice matters too, for example [ARM versus x86](/blog/arm-vs-x86-cpu-architecture-deep-dive/).
* **Storage:** lifecycle policies and tiering, retention limits, and deleting orphaned volumes and snapshots. Retention ties directly to data classification (section 11): keep only what you must. Logs, metrics and error events are storage too, so set retention and sampling for observability data.
* **Data transfer and managed services:** cross-region and internet egress add up quietly, and idle managed databases and queues keep billing.
* **Watch infrastructure agents create.** An agent can spin up resources in seconds and forget them. Require an expiry tag, create ephemeral environments that destroy themselves, and cap the budget of agent sandboxes.

### Know what your engineering tokens cost

Token spend scales with how much agents run: long loops, large contexts, retries and parallel agents. It is easy to ignore until the invoice arrives.

* **Measure per team, repo and ticket:** tokens in and out, cached tokens, model used, and cost.
* **Track outcomes, not volume.** The useful number is **cost per accepted change** (or per resolved ticket), including the human review time it took. Tokens consumed is a vanity metric, like lines generated.
* **Budgets with alerts per team,** reviewed on a regular schedule, with hard caps on loops and retries (see the tool-call limits in [Part 9](/blog/polyglot-fintech-part-9-generative-ai-fintech/)). A loop that runs unattended is the expensive failure.

### Reduce it: the right model, effort and context

**Match the model and effort to the task.** Most work does not need the strongest model at the highest effort. Use the cheapest option that passes your evals for that task:

| Task | Model tier | Effort |
|---|---|---|
| Formatting, renames, boilerplate, classifying and de-duplicating issues, drafting commit text | Small, fast | Low |
| Ordinary feature and bug work, writing tests, routine review | Mid-tier | Medium |
| Architecture options, hard debugging, concurrency, security review, Tier 3 changes | Strongest | High |

Treat that table as a starting point and tune it with evals: a fixed set of representative tasks you rerun for each model and effort level, so you can pick the cheapest combination that actually passes instead of guessing.

Other levers:

* **Keep context small.** Short instruction files, fewer comments (section 7), and retrieval of only the files that matter. Start a fresh session for a new task instead of dragging a huge history along.
* **Use prompt caching.** Stable prefixes such as the system prompt, instruction file and tool definitions can be cached, so repeated calls cost less. Amazon Bedrock supports prompt caching for Claude models. Check current pricing and limits for your model.
* **Batch non-urgent work.** Many providers discount batch or asynchronous inference. Overnight triage, bulk migrations and large reviews do not need an instant answer.
* **Use deterministic tools first.** Do not spend tokens on what a linter, formatter, type checker or test run can do. Run those cheap checks before an expensive agentic review.
* **Write better tickets.** Vague tickets cause retries and loops, and retries are where tokens go. Clear acceptance criteria (section 3) are also a cost control.
* **Do not optimize the wrong number.** A cheaper model that needs three retries and more human review can cost more than a stronger one that gets it right. Human attention is still the scarcest resource, so measure total cost, not just the token bill.

---

## Sources

* [Introducing Omnigent: a meta-harness (Databricks)](https://www.databricks.com/blog/introducing-omnigent-meta-harness-combine-control-and-share-your-agents)
* [Omnigent repository](https://github.com/omnigent-ai/omnigent)
* [Terraform MCP server is now generally available (HashiCorp)](https://www.hashicorp.com/en/blog/terraform-mcp-server-is-now-generally-available)
* [Data protection in Amazon Bedrock (AWS)](https://docs.aws.amazon.com/bedrock/latest/userguide/data-protection.html)
* [Foundation Model APIs compliance and data handling (Databricks)](https://docs.databricks.com/gcp/en/machine-learning/foundation-model-apis/compliance)
* [Sentry Seer issue fix (Sentry docs)](https://docs.sentry.io/product/ai-in-sentry/seer/issue-fix)
* [Build an automated debugging workflow with Seer (Sentry)](https://sentry.io/cookbook/self-healing-workflow-seer/)
* [Suspect commits (Sentry docs)](https://docs.sentry.io/product/issues/suspect-commits/) and [Issue owners (Sentry docs)](https://docs.sentry.io/product/issues/issue-owners)
