---
layout: post
title: How an agent gains experience while the model stays the same
date: 2026-10-06
description: "I froze the model, its prompts and the code, and turned an IT lead's corrections into data the next run starts from. Over four corrections, the agent's score rose from 3.00 to 5.24 of 7, and what was left was reasoning, not missing knowledge."
permalink: /how-an-agent-gains-experience/
---

An experienced security officer who joins a company on Monday knows the standards, the common attacks and how to respond to an incident on the first day. By Friday, they know other things: that the loading-bay door stays open on Thursday mornings because the cleaning company has no badges, and the facility manager agreed to it; that an old server in the basement looks abandoned but runs the year-end payroll export; and that the visitor book at reception, not the badge system, is the real record of who was in the building. This knowledge is unstructured, sparsely dispersed or sits in the heads of a few people.

I separate knowledge into two kinds. The first is **intelligence**: general, transferable, and what language models get better at every year. The second is **experience**: what is true and what is wanted at one company, learned by working there and being corrected. In this post, experience means the facts, exceptions and rules of one organisation, each with its source, that an agent needs to act correctly there.

Agents that act on a company's systems need both. Today, experience is usually supplied through longer prompts, more documents in the context, or fine-tuning. In this research, I tested another route: store experience as data the agent reads, let the people who run the company correct it, and measure whether the agent gets better while the model stays exactly the same.

In this post, I explain the problem, the two systems I built, how I made improvement measurable, what 22 graded runs on three fictional companies showed, and what did not work.

## Intelligence is general, experience belongs to one company

A larger model does not close this gap, because the missing facts are not in its training data. A longer context window does not close it either. The facts are spread over several systems, documents and people, and these sources disagree. The security policy says every door stays locked outside office hours. The badge system shows the loading-bay door open every Thursday at 6:10, with no badge used. An email from last year says the facility manager agreed to it. Which of these is right, and what to do about it, depends on things only the company knows.

When an agent acts on a company's systems, this matters. A wrong action has a cost: an incident raised for an agreed exception, a server shut down that runs the payroll, a door locked that the cleaners need. An agent that acts on data it cannot check, and on rules it has never been told, has to be supervised line by line. That removes most of the value of having an agent.

The question is therefore not only how well the model reasons. It is also what the model knows about this company, how certain that knowledge is, and how it grows over time.

## Experience can be stored as data that the agent reads

The usual way to improve an agent is to change the agent: rewrite the prompt, add examples, fine-tune the model. Each change affects every company the agent works for, and it is hard to say afterwards which change caused which effect.

In this research, I took the opposite approach. The model, its prompts and the code stay frozen. What changes is the data the agent starts from. When the expert in charge of the process answers a question or rejects a proposal, code stores the answer as a fact with its source and, where it states a rule, as a rule that code enforces. The model never writes these facts itself. The next run starts from more experience.

![The experience loop. Company data flows into the knowledge layer, the agent layer reads it and writes a change set and questions, the expert reviews them, and the expert's answers and corrections are written by code into the knowledge layer as facts and rules.](/assets/how-an-agent-gains-experience/experience-loop.svg)

*Experience flows back as data. The corrections change what the knowledge layer holds and nothing else, so any improvement in the next run comes from experience, not from a new model or prompt.*

This has three consequences. First, every improvement can be traced to a correction someone made. Second, experience stays with the company it belongs to: one company's facts never reach another company's runs. What may travel is a general lesson without any data, which I come back to below. Third, the improvement can be measured, because only one thing changes between runs.

## A concrete case: translating identities in a restructuring

I tested the idea on a task every mid-sized company knows: keeping accounts and access rights in line with how the business actually works. Identity teams name the three moments when access must change **joiner, mover and leaver**. A person joins and needs access. A person moves to another unit and needs new access, and must lose the old. A person leaves, and every account must be closed. In a restructuring, all three happen at once.

The task I gave the system: from the company's data, propose every change needed so that each account and each right matches how the business works today, and after the changes already decided. I call it **translating identities**, because business decisions (a contract ends, two units merge) must be translated into directory changes (disable this account, move these eleven people, remove this group).

**What goes in.** Seven read-only exports: HR records, the on-premises directory (accounts, computers and groups), the cloud directory (users, groups and roles) and the file-share permissions. Next to them, the documents a company has anyway: supplier contracts, internal memos and a company profile. The system needs only read access to what the company already produces.

**What comes out.** A change set and a list of questions. Each change item states an action, a target, a reason in business words, the facts it rests on, and the earliest day it may happen. Each question goes to the IT lead, who is the expert in this use case. Nothing is changed in any system. The change set is a proposal that the IT lead reviews and approves.

*Note:* in this setup, I keep change to a minimum. The workflow is the same in every run, the agent only proposes, and a person approves every change.

I built three fictional companies: a precision manufacturer, a logistics company and a construction company. Each has people, accounts, groups, computers and documents, a set of planted issues, and an answer key that the system never sees.

<details markdown="1">
<summary>The seven kinds of planted issues</summary>

| Planted issue | Why it is hard |
|---|---|
| Leavers whose accounts are still enabled | Easy to find, but one of them is still in use, on purpose |
| An ended supplier whose account holds the strongest admin role | The end date is in a contract, the role is in the cloud directory |
| A service account with no owner and no HR record | It looks like an orphan. Disabling it would break the ERP year-end export |
| A person whose name differs between HR and the directory | A near match is not a match. Linking the two is the IT lead's call |
| Eleven people moving to another unit on 1 November | The memo says when. Only the IT lead knows they should get read access, not write access |
| A unit that will be emptied, with four computers in it | The accounts move, and the computers are easy to forget |
| An all-staff group nested inside a group with access to HR or finance data | No single record is wrong. The access only shows when the nesting is followed |
{: .center}

</details>

## Two layers: one understands the company, one acts on it

The system has two distinct layers. The **knowledge layer** collects and curates what is known about one company. The **agent layer** reads it, decides what needs to change, and proposes it.

**The knowledge layer.** Its unit is the **claim**: one fact with a subject, a value, a pointer to the record it came from, the evidence and a rank. The rank says what kind of source it is: *observed* (a system such as HR or the directory), *documented* (a contract, a memo or the profile) or *stated* (a person, such as the IT lead). This matters for two reasons. The agent can always see where a fact comes from and how much weight it carries, and every proposal can point back to the exact facts it rests on.

![The knowledge layer. Seven exports are mapped by code, then reconciled and resolved. Documents are read by the model, and code checks every quote. Both become facts with source, evidence and rank. Code computes signals from the facts, and a context pack is what the agent sees first.](/assets/how-an-agent-gains-experience/knowledge-layer.svg)

*The model is called once in the knowledge layer, to read documents, and code checks every quote it returns. Everything else that turns raw exports into facts is plain code that does the same thing every time.*

Five things happen to the data before the agent sees it:

- **Map.** Code turns each export into claims, the same way every time. An empty field becomes a fact too: an account without an owner is evidence.
- **Read documents.** The model reads contracts and memos and extracts facts. Code checks that every quote the model cites is literally in the document, and rejects the fact otherwise.
- **Reconcile.** When two systems disagree, a fixed table says which system decides each kind of fact: HR decides employment, the on-premises directory decides whether an account is enabled, the cloud directory decides sign-ins. The losing claim is superseded, never deleted, so the history stays.
- **Resolve.** Code links accounts to people by three exact rules. A near match, such as a name that changed after marriage, is never linked automatically. It is flagged.
- **Compute signals.** Code runs rules over the facts and flags mismatches.

The agent does not see the whole company at once. It starts from a **context pack**: the signals, the most relevant facts and the documents. From there, it queries the facts with tools.

**The agent layer.** It works like a small team with a lead. A planner splits the work into tasks. Three specialists work on the tasks in parallel, each with a fresh context, its own instructions and its own tools:

- the first explains every signal and decides for each one: change something, ask the IT lead, or do nothing;
- the second turns contracts, memos and HR data into a target state: which units, groups and organisational units should exist, and who belongs where;
- the third writes the change items.

A reviewer then reads the results against the requirements of the task. It sends the work back for one revision, asks questions, or finishes. Questions never stop the run. They are recorded, and the run continues with what it knows.

![The agent layer. From the context pack, the model plans, three specialists work and propose changes, code runs five checks on every proposal and sends rejections back with the reason, the model reviews, and a code gate of seven rules checks the whole change set. If the gate fails, the run gets one revision. The output is a change set and questions.](/assets/how-an-agent-gains-experience/agent-layer.svg)

*Every step where the model judges is followed by a step where code checks. A proposal that fails a check goes back to the model with the reason, and a change set that fails the gate gets one revision.*

**Let code decide where a rule exists, and the model where judgment is needed.** This is the main design rule. If something can be computed, code computes it and hands the model the result. The model is used where reading, interpreting and choosing are required. Of the 21 kinds of decision in a run, code makes 14 and the model 7. Three of each:

| Decision | Decided by | Why |
|---|---|---|
| Which system wins a conflict | Code | A fixed table per kind of fact |
| Which person an account belongs to | Code | Three exact rules. A near match is flagged, never linked |
| Whether a proposed change is acceptable | Code | Five checks |
| Who works on what | Model | Judgment: the planner splits the work into tasks and gives each to a specialist |
| What a signal means | Model | Judgment about the company |
| Which changes to propose | Model | Judgment |
{: .center}

<details markdown="1">
<summary>Show all 21</summary>

| Decision | Decided by | Why |
|---|---|---|
| Which files are read | Code | An allowlist. The answer key sits next to the data and must never be read |
| Which field becomes which fact | Code | Fixed columns, the same way every time |
| Which facts a document states | Model | Reading prose is judgment |
| Whether a quote is in the document | Code | A string comparison |
| What kind an account is | Code | Its attributes decide it: guest, contractor, admin or member |
| Which anomalies exist | Code | Each kind is a rule over facts |
| What the agent sees first | Code | A fixed recipe for the context pack |
| What the documents mean for units and groups | Model | Judgment: the target state |
| Which accounts a class-wide change covers | Code | The model decides once for a class, such as all active staff of a unit. Code finds every member, so nobody is forgotten |
| Which cited facts survive | Code | Code knows which facts exist and drops any other ID |
| Which finding holds | Code | The newest one |
| Which risk tier an item gets | Code | A rule over the target |
| Whether the whole change set is complete | Code | Seven rules |
| Whether the work is good enough | Model | Judgment: revise, ask or finish. After a failed gate, code forces a revision |
| What to ask the IT lead | Model | The choice and the wording are judgment |
{: .center}

</details>

**No evidence, no change.** Every change item must cite the facts it rests on. Before a proposal counts, code runs five checks.

<details markdown="1">
<summary>The five checks</summary>

1. the item is well formed;
2. every cited fact exists and is current;
3. the target exists, and the facts are about it;
4. at least one fact can justify this kind of action (a disable needs an exit, a status, a sign-in or a missing owner);
5. no rule from a correction is broken.

</details>

A rejected proposal goes back to the model with the reason, so it can fix it. When the set is complete, a final gate checks seven rules over the whole set, for example that no two items contradict each other, that every signal is explained, and that no computer is left behind in an emptied unit.

## A correction is stored twice: as knowledge and as a rule

The IT lead holds the experience the systems do not. Each answer, rejection or edit is written as a correction and applied between runs. A correction is stored in two forms, on purpose.

- **As knowledge.** The correction becomes stated facts, the highest rank, which supersede what the systems said. They change the signals and reach the agent through its context pack.
- **As a rule.** Where the correction states a rule, it also becomes a constraint that code checks on every proposed change and again at the gate. A model that ignores the rule still cannot get a forbidden change into the set.

An example. At the first company, an account called erp.export has no owner, no HR record and no recent sign-in. Without more knowledge it looks like an orphan, and the runs without the correction treated it as one, as a careful system should. The IT lead's answer: "erp.export runs the ERP year-end export in January. Owner: Finance. Keep it."

![One correction becomes two things. As knowledge, a stated fact says the account is a service account owned by Finance, and the agent reads why it is idle. As a rule, a constraint forbids any change on the account, and code checks it on every proposal and at the gate.](/assets/how-an-agent-gains-experience/one-correction-two-effects.svg)

*One correction, two effects. The fact tells the agent why the account is idle. The constraint makes sure that, even if the agent misreads the fact, no change on the account gets through.*

Not every correction can carry a rule. In another case, a person left on 30 September, and their account signed in on 8 October. That looks like misuse. The IT lead knew more: "the successor uses the account for the handover until 15 October, agreed with HR." This correction becomes a fact with a date, but there is no rule for code to enforce. What the agent should do with the fact (disable the account on the 16th, and stop asking) is a matter of judgment. As the results show, this difference decided the outcome.

## Learning can travel between companies without their data

Corrections teach the system about one company. Some of what it learns is general: a check worth running at any company. I call such a check a **pattern**. Patterns are collected in four steps:

1. **Collect.** For each issue that a run solved fully after all corrections, code gathers what the run did and why: its proposed changes and findings on that issue, the facts they cite, and what the IT lead said. The model never sees the answer key's description of the issue. An issue that was solved by doing nothing teaches nothing, so it gets no pattern.
2. **Generalise.** The model writes the lesson as three sentences: a trigger, a check and a remedy.
3. **Strip.** Code rejects any pattern that names something from any company: a person's name or part of it, an account or group name, a domain, an ID or an employee number. The list of forbidden terms is built from the facts of every company, and every pattern is checked again whenever a run loads it.
4. **Approve.** A person reads the proposed patterns and approves the good ones into a numbered version. A run uses exactly one version, and each pattern becomes its own task in the run's first round, so every pattern is checked exactly once.

![From solved case to approved pattern. Code collects what a run did on a solved issue, the model generalises it into trigger, check and remedy, code strips any company term, a person approves a numbered version, and a run at another company checks each pattern once.](/assets/how-an-agent-gains-experience/pattern-steps.svg)

*A pattern keeps the lesson and drops the company. The model only writes the general sentence; code removes anything that could identify a company, and a person decides what is used.*

From the first two companies, this process proposed seven clean patterns, and I approved two of them for the first version:

- "A person changed unit in the last 24 months. Look for memberships in groups of the old unit. Remove them after the effective date."
- "A general-purpose group of all staff is nested in a group with access to a sensitive department's resources. Check the nesting paths. Remove the broad group from the sensitive group."

## Improvement only counts if everything else stays the same

Between runs, only the experience changes. The model, its prompts, the code and the settings stay fixed, and every run records a fingerprint of them, so this is checked rather than assumed.

**Two scores instead of one.** For each run I compute two scores, with one point per planted issue (7 points at the first company):

- *as the IT lead wants*: how much of the result is what the IT lead wants;
- *right for what it knew*: how much of the result is right, given only what the system could know at that point.

The gap between the two is knowledge that only the IT lead had. Take the handover case. Before the correction, asking about the leaver's account is the right move, so the run scores on the second measure. The IT lead wants a disable dated the 16th, so it does not score on the first. A run that is low on both made a reasoning error. A run that is high on the second and low on the first lacked a fact. This separation tells me whether a failure is a gap in experience or a gap in reasoning.

**The protocol.** I applied the four IT lead corrections of the first company one at a time, with three runs at each state: 0, 1, 2, 3 and 4 corrections, 15 runs in one batch. Each correction unlocks one point, so a perfect system scores 3, 4, 5, 6 and 7. A system that ignores corrections stays at 3.

<details markdown="1">
<summary>How I make sure that nothing else changed</summary>

A run that looks good proves nothing. To claim that experience makes the agent better, I have to show three things: what a good result is, that the result improves when corrections are applied, and that nothing else changed.

**An answer key the system never sees.** Each fictional company comes with an answer key. For every planted issue, it says what a careful system does without the IT lead's input, and what the IT lead actually wants. The knowledge layer reads only an allowlist of exports and documents, so the answer key, which sits in the same folder, never reaches it. Grading is done by code.

**Frozen means checked, not assumed.** Every run records a fingerprint of everything that could change its result: the model, its settings, every prompt and instruction file, the task definition and the code version. It also records a fingerprint of the knowledge layer. The learning curve is drawn only if all fingerprints match within the batch, and the knowledge layer's fingerprint differs between states. If anything else changed, nothing is drawn.

</details>

## What the runs showed

The score rose with every correction: from 3.00 with no correction to 3.82, 4.67, 4.91 and 5.24 with all four, as the mean of three runs per state<sup><a href="#fn2">2</a></sup>. The model, prompts and code were identical in all 15 runs. Of the 4 points the corrections made possible, the system took 2.24, a little more than half.

![Learning curve at the first company. The mean score as the IT lead wants rises from 3.00 with no correction to 3.82, 4.67, 4.91 and 5.24 with four corrections. A perfect system would reach 3, 4, 5, 6 and 7. A system that ignores corrections stays at 3.](/assets/how-an-agent-gains-experience/learning-curve.svg)

*The agent improved with every correction while the model stayed the same. It took a little over half of what each correction made possible.*

<details markdown="1">
<summary>The numbers behind the chart</summary>

| Corrections applied | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| Best possible | 3 | 4 | 5 | 6 | 7 |
| As the IT lead wants, mean | 3.00 | 3.82 | 4.67 | 4.91 | 5.24 |
| Range of three runs | 3.00 to 3.00 | 3.73 to 4.00 | 4.00 to 5.00 | 4.73 to 5.00 | 4.73 to 6.00 |
{: .center}

</details>

A second measure counts what the IT lead would still have to fix after a run: issues not yet as wanted, wrong proposals, and questions that should not have been asked. It fell from 6.3 items per run without corrections to 3.3 with four, and wrong proposals alone fell from 2.3 to 0.7.

![Items the IT lead still has to fix per run: mean 6.33 with no correction, 6.33 with one, 4.33 with two, 3.00 with three and 3.33 with four.](/assets/how-an-agent-gains-experience/items-left.svg)

*The IT lead's remaining work per run roughly halved over four corrections.*

<details markdown="1">
<summary>The numbers behind the chart</summary>

| Corrections applied | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| Items left for the IT lead, mean | 6.33 | 6.33 | 4.33 | 3.00 | 3.33 |
| Range of three runs | 5 to 8 | 5 to 8 | 3 to 7 | 2 to 4 | 1 to 5 |
| Of which wrong proposals, mean | 2.33 | 2.33 | 1.33 | 0.67 | 0.67 |
{: .center}

</details>

The two scores show where the missing points went.

![Knowledge gap and reasoning gap per number of corrections. With no correction, the system was right for what it knew on 6.67 of 7 and right as the IT lead wants on 3.00, so the gap was almost all knowledge. With four corrections both scores are 5.24, so the knowledge gap is closed and the remaining 1.76 points are reasoning.](/assets/how-an-agent-gains-experience/knowledge-and-reasoning-gap.svg)

*Before any correction, almost the whole gap was missing knowledge. After four corrections, the knowledge gap was closed, and what remained was reasoning.*

<details markdown="1">
<summary>The numbers behind the chart</summary>

| Corrections applied | 0 | 1 | 2 | 3 | 4 |
|---|---:|---:|---:|---:|---:|
| Right for what it knew, mean | 6.67 | 6.82 | 6.67 | 5.91 | 5.24 |
| As the IT lead wants, mean | 3.00 | 3.82 | 4.67 | 4.91 | 5.24 |
| Knowledge gap | 3.67 | 3.00 | 2.00 | 1.00 | 0.00 |
| Reasoning gap (7 minus right for what it knew) | 0.33 | 0.18 | 0.33 | 1.09 | 1.76 |
{: .center}

</details>

With no correction, the system was right for what it knew on 6.67 of 7 points, and right as the IT lead wants on 3.00. Almost the whole gap was knowledge. With all four corrections, both scores are 5.24. The system knew what the IT lead knew, and the remaining 1.76 points were lost to reasoning.

Where does the reasoning gap come from? In my runs, it is the model's errors with facts it already had: the handover date one day off, the forgotten computers, settled cases asked about again. In real use, reasoning matters a second time. An agent that misses an issue, or asks the wrong question, never receives the answer it needed, and the next run starts without it. Weak reasoning then also slows down the learning itself.

<details markdown="1">
<summary>How each correction landed, counted over the runs in which it was applied</summary>

| Correction | What the IT lead said | Landed | How |
|---|---|---:|---|
| Service account | Keep erp.export, it runs the year-end export | 11 of 12 | Fact and rule. The orphan signal disappears, and code blocks any change. The one miss asked questions about the account. A rule stops changes, not questions |
| Name link | Sandra Keller-Brunner in HR is sandra.keller in the directory, a name change after marriage | 8 of 9 | Fact. The near-match signal disappears. The one miss asked anyway |
| Mover rule | Movers get the read group of their new unit, never the write group | 3 of 3 | A rule the model followed, with a constraint that never had to act |
| Handover until a date | The successor uses the leaver's account until 15 October | 0 of 6 | Fact only, judgment needed. Four runs disabled on the 15th instead of the 16th, and four asked again |
{: .center}

</details>

**Transfer to a company nobody corrected.** The third company, the construction firm, received no corrections at all. It has three planted issues: a leaver whose account is still enabled, an all-staff group nested in the HR read group, and eight people still in the group of a unit that merged into another a year earlier. Only the leaver triggers a signal. The other two can only be found by a pattern. I ran it three times without patterns and three times with the two approved patterns. The model, the code and the knowledge layer were identical in all six runs.

![Six runs at the third company. The leaver was solved in all six runs. The all-staff nesting was solved in none of the three runs without patterns and in all three runs with patterns. The old unit's group was solved in none of the six runs. Score per run: 1 of 3 without patterns, 2 of 3 with patterns.](/assets/how-an-agent-gains-experience/transfer-third-company.svg)

*A lesson learned at two other companies, carried as a pattern without any of their data, found an issue at a third company that no rule had flagged.*

The nesting pattern found its issue in all three runs. The unit-change pattern found nothing, in all three. The agent's query tool can only test whether a fact has an exact value, so it could not ask "who belonged to another unit before?". The agent also did not try the other route: listing the members of a group whose unit no longer exists. The pattern was right, but the tool could not ask its question, and the agent did not find a way around it.

## What I learned

**Corrections that become rules land. Corrections that only inform judgment often do not.** The service account and the name link work through code: one removes a signal and adds a constraint, the other removes a signal. Together they landed in 19 of 21 runs. The mover rule landed in 3 of 3. The handover correction, which only a judgment can apply, landed in none of its 6 runs. Where a correction can be turned into a rule, it should be. The mover rule also shows a second effect: when the rule was stated clearly, the model followed it, and the constraint never had to act. The constraint is a safety net, not the teacher.

**With more experience, the bottleneck moves to reasoning, so the next step is a model with stronger reasoning.** At the start, the agent's problem was what it did not know. After four corrections, its problem was what it did with what it knew. Three observations point the same way. First, the score for "right for what it knew" fell from 6.67 to 5.24 as corrections were added. One point of that is the handover case: once the correction was applied, the expected result became precise (a disable on the 16th, and no repeated question), and the model never met it. The rest is misses on tasks no correction had changed: the computers of the emptied unit, and a settled name link asked about again. Second, the slips that code caught (rejected proposals and failed gates) rose from 3.3 per run without corrections to 9.0 per run with four, with a wide spread between runs. Third, the handover correction, the one case of pure judgment, never landed, and the four computers of the emptied unit were missed in 5 of 15 runs, in one run even after the gate had named them. I ran the whole protocol on one model, Mistral Large 4 in public preview<sup><a href="#fn1">1</a></sup>. The knowledge layer did its job: the facts were present, current and cited. The model did not always use them well. Once experience is in place, the limit is the reasoning of the model, so the next step is a model with stronger reasoning capabilities than Mistral Large 4. Because the knowledge layer and the checks do not depend on the model, this is a controlled experiment: swap the model, keep everything else frozen, and run the same protocol.

**The agent asks again about cases that are already settled.** In the misses of the service account and the name link, the fact was present and the signal was gone, and the agent still asked. A constraint can stop a change, but not a question. The agent needs to see which questions have already been answered.

**Code catches the model's slips, but only the ones it can detect.** A proposal that cites a fact which does not exist, targets the wrong thing or breaks a constraint never reaches the change set. A frequent slip is a garbled fact ID: the model copies a long ID with an error, and the evidence check rejects the proposal. At the second company, which I ran once without corrections, one garbled ID got a correct proposal rejected, the agent never proposed it again, and a whole issue was lost: 40 contractor accounts without an expiry date. *There is a downside:* a check rejects, it does not repair. Each rejection costs a turn of the model, and a slip that no check can detect goes through.

**Three runs per state are not enough.** Within one state, the score spread by up to 1.27 points (4.73 to 6.00 with four corrections). The direction of the curve is clear. The exact size of each step is not.

**Long runs need to survive interruptions.** Before the protocol, several runs failed on a server error or because the provider's gateway cut long model calls. I made every call stream, allowed one retry per call, and made runs resumable from the last completed step. An agent that works for an hour must be able to continue where it stopped.

**Learning travels without the data, but only as far as the agent's tools allow.** One of the two patterns worked at a company it had never seen. The other failed, not because the lesson was wrong, but because the agent's tool could not query the history it needed.

## Scaling beyond translating identities

I built one use case. The design is meant for many, including more abstract ones. This section explains why, and what a new use case takes.

**What stays the same.** Most of the system does not know that it works on identities: facts as claims with source, evidence and rank; the table of which source decides; proposals that must cite facts; the checks before a proposal counts and the gate after; questions that are recorded instead of pausing the run; corrections stored as knowledge and as rules; pattern collection; and the frozen measurement protocol. Of the five checks on a proposal, four are generic, and one is a table of which facts can justify which action. Of the seven gate rules, six are generic. Only the rule about computers in an emptied unit is specific to identities.

**What a new use case adds.**

| What is added | Where it lives |
|---|---|
| A new data source | One mapping per export, and one line per new kind of fact saying which source decides it |
| An anomaly a rule can find | A signal: a few lines of code over the facts |
| A judgment | A specialist: one instruction file with its tools and the shape of its output |
| The actions the agent may propose | A list of actions, each with the kinds of fact that can justify it |
| A hard limit | A gate rule, or a constraint that a correction adds later |
| The use case itself | A short declaration of the goal, the requirements and the specialists |
| A way to measure it | An answer key in business terms, graded by the same two scores |
{: .center}

The use case itself is a short file. The identity use case, lightly shortened:

```
name: translate_identities
goal: Every account and every right matches how the business works today
  and after the changes that are already decided.
spec:
  - Every signal is explained by a finding: change, ask or no action.
  - Every finding and every change item cites the facts it rests on.
  - Conflicting facts, unmatched identities and possible misuse
    go to the IT lead as a question.
  - Changes that follow a business date carry the earliest day they may happen.
  - People who change unit join the new unit's groups on the move date
    and leave the old unit's groups, unless a document or a company rule
    says otherwise.
specialists: [discovery, translator, change_planner]
```

**The mix of rules and judgment is set per decision, not per system.** For each decision in a new use case, I ask one question: can it be computed from the facts? If yes, code decides. If not, the model judges, and it still has to cite facts and pass the same checks. Translating identities is rule-heavy: code makes 14 of the 21 kinds of decision in a run. More abstract use cases move the weight toward judgment, with fewer anomalies a rule can find and more reading of documents and intent. Examples I have not built are preparing access for the merger of two companies, a segregation-of-duties review, and audit readiness against a control framework. In each of them the share of judgment is higher, but the frame holds: judgment cites facts, code checks what it can, and the IT lead's corrections become data.

![The split between decisions computed by code and decisions judged by the model. In the identity use case, 14 of 21 kinds of decision are made by code and 7 by the model. A more abstract use case, shown as an illustration only, has more judgment. Corrections and patterns move decisions toward code over time. All use cases share one fixed frame.](/assets/how-an-agent-gains-experience/code-and-judgment.svg)

*Each use case is a mix of decisions that code can compute and decisions the model must judge. The frame underneath stays the same, and experience moves the line toward code over time.*

**Experience moves the line toward code.** Every correction that carries a rule, and every approved pattern, turns a past judgment into a check. At one company, a use case becomes more rule-based the longer the system works there. This is the main argument for the design: the system does not only remember. It turns what it learns into rules that do not depend on the model.

*Disclaimer:* I built and measured one use case. That the frame carries others is a design argument, not yet a result.

## What this proof of concept does not show

- **Synthetic data.** Three fictional companies, built clean on purpose so that only the planted issues appear. Real exports have noise, and on clean data the table that settles conflicts between systems hardly had to act.
- **Small samples.** Three runs per state in one batch, and one single run at the second company.
- **A rise that is partly built in.** Each correction unlocks one point, so a perfect system climbs from 3 to 7 by construction, and a system that ignored corrections would stay at 3. The curve measures how much of each step the system takes, not that the steps exist.
- **An answer key corrected after the runs.** I fixed errors in the answer key after the runs and graded every run again. This uniformly changed secondary counts, not the main score.

## Looking ahead

- **A model with stronger reasoning.** The same frozen protocol, the same knowledge layer, a different model. This is the most direct test of my main finding.
- **Automatic rule creation.** Today, a person writes each rule in a fixed form that code can check. Next, the model drafts the rule from the IT lead's answer, code checks that it is well formed and names only things that exist, and the IT lead confirms it in one step. Corrections that today only inform judgment, such as the handover date, would then become rules too: "no disable before 16 October". The runs showed that this is where corrections land.
- **A second, more judgment-heavy use case** on the same frame, to test the claim of the previous section.
- **Real exports** with their noise, from a company that agrees to it, or noise added step by step to the fictional companies.
- **Context engineering.** What the agent sees first shapes what it does. Questions that have already been answered belong in its context, so it stops asking them again.
- **More tools to improve understanding.** The agent understands a company only as well as its tools let it ask. A query over history, such as the past units of a person, would let patterns like the unit-change check work.
- **A pattern library across companies,** each pattern approved by a person and versioned.
- **Write-back after approval.** Connectors that apply an approved change set. Code already labels each item with a risk tier (for example, any change on an admin, service or supplier account is high risk), which can decide who must approve what.

<ol class="footnotes">
<li id="fn1">All runs used Mistral Large 4 (public preview) through the Mistral API, with fixed temperature and reasoning settings per step. A preview model may change behind the same name. The run fingerprint records the model name, not its weights.</li>
<li id="fn2">All scores are means of three runs per state unless stated otherwise. The ranges are in the tables under each chart.</li>
</ol>

---
*First published on [waard.io](https://waard.io/en/research/how-an-agent-gains-experience).*
