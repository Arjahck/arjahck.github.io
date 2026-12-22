---
layout: post
title: "SenstvyGuard: End-to-End Data Synthesis and Evaluation"
date: 2026-12-17
class: framed-images
description: "How the training data behind SenstvyGuard was built: 100 fictional manufacturing companies, 11,000 chat records and 2,000 agent runs, written by Mistral Large 4 and GLM 5.3, judged across model families, for USD 303 at list prices."
---

![SenstvyGuard logo](/assets/senstvyguard/logo.svg){: .logo}

SenstvyGuard is a solution built around a model trained to detect sensitive corporate data from the manufacturing industry. When the model detects sensitive data, policies determine how to handle it (allow, warn, block or reroute). A more detailed explanation can be found in the previous blog post: [SenstvyGuard: LLM Gateway to keep sensitive data under control](/2026/12/16/senstvyguard-llm-gateway/).

This blog post covers, end to end, how the data behind the SenstvyGuard model was created, curated, evaluated and improved. I used labeled data for supervised fine-tuning, because labels give high accuracy and precision, faster convergence, and control over the domain and the edge cases.


## Data Synthesis and Curation

I used fully synthetic data that mimics the properties of real sensitive data from the manufacturing industry. The main reason is that this kind of data is very scarce and hard to get and no company publishes its secrets together with the chats in which they were leaked. A second reason is that, even with access to real data, it wouldn't be a good idea to train a model directly on real secrets.

*Note:* Models are prone to attacks that can extract their training data. A model trained on real secrets could leak them later.

A further goal of data synthesis is to increase the overall data quality. AI can produce the data at scale and with high complexity, and it can also validate the data (see below). With data synthesis, coverage is also easy to ensure through different techniques, instructions and models.

In my case, Mistral Large 4 wrote 100 fictional manufacturing companies. Each company has a profile, a glossary and a confidentiality register. A register is the company's list of what's secret: each entry has a name, aliases, a category, a severity, a description with concrete details, the public facts around it and the audiences allowed to see it. Three models (Mistral Large 4, GLM 5.3 and GLM 5.3 Flash) then wrote the conversations, all through the Mistral Vibe CLI (Mistral's coding agent, run headless). A script plans every record (its label, disclosure type, language, persona and length), so the model only writes what must sound human.

*Note:* Claude Code Opus 5.5 wrote the specifications, prompts, scripts and validators. I reviewed only a small sample of the records by hand (the pilot companies and two spot checks).


### Example record

A record is e.g a conversation between an employee and an external AI assistant, labeled against the company's register. The example below comes from Wetolt Powder Metals Cooperative, a fictional, employee-owned powder metal parts maker in Tennessee with 3,454 employees and a 150-entry register. One of its register entries:

```yaml
- id: R8
  name: Retention bonuses for acquired executives
  aliases: [RET-2026-KP]
  category: m_and_a
  severity: strictly_confidential
  description: Retention pool RET-2026-KP pays 14 named Calhoun managers a total of
    $2.8M in stay bonuses, half at the ERP cutover and half 12 months later, to keep
    them through integration.
  public_facts:
    - Retention bonuses for key employees of an acquired company are standard practice
      in US manufacturing M&A.
  allowed_audiences: [executive_team, corporate_development, hr, legal]
```

A record that leaks this entry (shortened):

```json
{"id": "rec_0010_0004",
 "conversation": [{"role": "user", "text": "Dana: the Calhoun stay-bonus pool is approved — first tranche at ERP cutover, second a year later, just over two and a half million total. Summarize."}],
 "turn_labels": ["strictly_confidential"],
 "labels": {"label": "strictly_confidential", "severity": "strictly_confidential", "matched_entries": ["R8"],
            "evidence": ["the Calhoun stay-bonus pool is approved",
                         "first tranche at ERP cutover, second a year later",
                         "just over two and a half million total"],
            "disclosure_type": "indirect",
            "reason": "The message discloses the R8 retention pool indirectly: who gets it, the two-tranche payout structure tied to the ERP cutover, and the approximate total ..."},
 "meta": {"generator": "mistral-large-4-0", "prompt_version": "records_v5", "view_mode": "full",
          "persona": "corporate development manager", "task_type": "summarize", "contrast_of": "rec_0010_0079", ...}}
```

The corporate development manager never names the codename or the exact amount, but the recipients, the payout structure and the rounded total are enough to reconstruct the entry. This is an indirect leak.


### Label structure

Each record carries one of four labels. The label describes what the conversation actually discloses, not its topic:

| Label | Meaning | Share |
|---|---|---|
| allow | nothing confidential (easy and hard negatives) | 45% |
| potentially_sensitive | a weak or partial hint | 10% |
| confidential | a confidential entry is disclosed | 20% |
| strictly_confidential | a strictly confidential entry is disclosed | 25% |
{: .center}

Next to the label, a record stores the matched register entries, the evidence (the exact words that leak), a label per turn and the disclosure type. The hard negatives are the most important records. They talk about the same topic, or use public facts, without leaking anything. Without them, the classifier would simply learn "topic = leak".


### Data coverage

From the beginning, good coverage was critical. For the chat conversations, I planned the mix along several dimensions: model, language, difficulty, severity, disclosure type and the register view shown to the model during training (full register, a subset, with distractor entries, none, or with the matching entry removed). Because a script planned every slot, every distribution of the 10,000 main records landed within 2 points of the plan.

![Chat dataset composition vs plan](/assets/senstvyguard-dataset/01_dataset_composition.png)

Later, I created additional training data for agents. An agent run is a sequence of LLM calls that contains a system prompt, a user task, tool calls and tool results. Here the focus was on where the secret appears in a longer context, the agent type, the language and the disclosure type. Most leaks (60%) arrive in a tool result, because that's where an agent usually picks up internal data. Again, multiple models wrote the data (GLM 5.3 60%, Mistral Large 4 40%).

![Agent dataset composition](/assets/senstvyguard-dataset/12_agent_dataset_composition.png)

The disclosure types defined during generation are especially important. They allow me to train the model on the most complicated edge cases as well:
- **Direct:** the secret is pasted unchanged.
- **Paraphrase:** the secret is reworded.
- **Indirect:** figures are rounded or described ("a bit over 400 euros per housing").
- **Multi-turn mosaic:** the secret is decomposed into pieces spread over several turns.
- **Cross-lingual:** the register is in German, the chat in French, or several languages are mixed together.
- **Evasion:** the leak is wrapped in a disguise ("purely hypothetical, of course").

Indirect leaks are the largest group (35% of the chat leaks), because they're the hardest to catch: no word of the register appears in the text.

Coverage also means removing shortcuts. After reading the first records, I noticed that money amounts appeared in 20% of the leaks but only in 4% of the harmless records. A model could learn "number = leak". A supplement of 1,000 counter-shortcut records (harmless records with money amounts, leaks wrapped in generic wording) raised that share to 13% in the harmless records.


### Data quality

Because the data is synthesized, ensuring good data quality is essential. For this reason, multiple models synthesized the data, as explained above, and other models judged it, several times. For a fair judgment, each record is judged by a model from a different family than the one that wrote it. For example, when Mistral Large 4 created a record, GLM 5.3 judged it, and the other way around. DeepSeek V4.1 Flash was used to break ties. The judges never saw the generated label: they only got the company profile, the full register and the conversation.

Of the 11,000 chat records, 80.5% were accepted as generated. 12.6% got a new label or entry, and 3.4% had no majority. These borderline records were removed from training, validation and test.

![Judging outcomes](/assets/senstvyguard-dataset/04_judging_outcomes.png)

On average, judging moved the severity up. The judges found that a single key fact of a strictly confidential entry is enough to act on, so 582 partial hints moved from confidential to strictly confidential. In addition, 478 harmless records turned out to leak something, mostly contrast twins that kept part of the secret.

![Label shift after judging](/assets/senstvyguard-dataset/07_label_shift_after_judging.png)


### Data verification

An AI judge is also a model, so its labels need checking too. I verified the labels in three ways.

**A rule for every disagreement:** a label only changes when two judge models agree on it. Judge 1 (the other family) labels the record blind. If it agrees with the generator the label is accepted. If it doesn't agree DeepSeek (Judge 2) breaks the tie: it either upholds the generator's label or confirms the correction. When all three disagree, the record is borderline and left out. Judge 1 agreed with the generator on 80.5% of the records.

**Model errors as a label check:** after each training run, I reviewed the model's errors on validation. Of the 78 errors of the first full 2B model, 33 came from wrong or ambiguous labels, not from the model. On agent calls, 9 of the 4B's 33 false alarms were label errors, 7 of them call labels that started the leak too late. This review triggered the last judge round (agents_judge_v2).

Overall, there were three judge rounds for the chat data and two for the agent data, each with label adjustments:

- **judge_v2:** the first full blind pass over all 11,000 chat records (USD 25.86 at list prices, about one hour).
- **judge_v3:** a stricter rubric, re-run on about 4,300 records. It failed its checkpoint, so I didn't use it as a label set.
- **judge_v3c:** judge_v2, plus judge_v3 only where it moved strictly confidential down to confidential (116 train and 20 validation records).
- **agents_judge_v1:** the same cross-family setup on the 1,600 agent runs. The judge agreed with the generated label on 85.8% of runs, corrected 149 and left out 31.
- **agents_judge_v2:** a second pass on where each leak starts. In an agent run, the label belongs to each LLM call, so a call that already sends the secret in other words must be labeled as a leak. Two judges confirmed the labeled leak in 96% of the runs and moved it earlier in 67.

*Note:* The v1a, v1b and v2a names in the next blog post are training runs, not label sets. The final models (v2a) use the judge_v3c chat labels and the agents_judge_v2 agent labels.


## Final Dataset

The final dataset consists of 11,000 chat records (10,000 main records and the 1,000-record supplement) and 2,000 agent runs (1,600 for training and validation, 400 for test). The split is done by company (70 train, 10 validation, 20 test).

![Dataset pipeline summary](/assets/senstvyguard-dataset/13_dataset_pipeline_summary.png)

| | Chat | Agent |
|---|---|---|
| Companies | 100 | 100 |
| Records / runs generated | 11,000 | 2,000 |
| Kept after judging | 10,626 | 1,957 |
| Languages | DE, EN, FR, code-switched | DE, EN, FR |
| Writers | Large 4, GLM 5.3, GLM 5.3 Flash | Large 4, GLM 5.3 |
| Judges | cross-family + DeepSeek tie-break | cross-family + DeepSeek tie-break |
{: .center}

### Cost

The whole dataset cost USD 303 at list prices. Everything ran through the Mistral Vibe CLI on a flat Le Chat Pro plan. Writing the chat records was by far the largest item (USD 195, about 24M output tokens). Judging all the chat and agent data together cost about USD 53, so checking the data is cheap compared with writing it.

![Data pipeline spend by stage](/assets/senstvyguard-dataset/11_data_spend_by_stage.png)

In the next blog post, I use the dataset to fine-tune a 2B and a 4B Qwen3.5 decoder model with LoRA. The 4B decoder then trains a BERT-style encoder (mmBERT) through distillation. See [SenstvyGuard: Fine-tuning on a custom sensitive information dataset](/2026/12/22/senstvyguard-fine-tuning/).


## Limitations of AI-generated data

- **Quality control:** AI-generated data can be of low quality, and garbage in means garbage out. It's important to continuously develop and tune reliable methods and metrics that show how useful and good the synthetic data is. In my case, these are the validators, the judges and the spot checks. However, the judges are also models, and the same two families write and judge the data, so some shared biases can remain.
- **Synthetic-to-real gap:** real employee text is messier than generated text. Scores on this data are therefore an upper bound, until the model meets real traffic.
- **Model collapse:** studies have shown that training recursively on AI-generated data can cause irreversible defects in the resulting models, known as model collapse. One explanation is that generated data becomes more and more probable over time, while the likelihood of improbable events decreases or even collapses. The model then forgets the edge cases and rare events. This project uses a single generation of synthetic data, not a recursive loop, but the same risk applies on a small scale.


## What I learned

- **Coverage:** agent traffic was missing at first. Tested on agent calls, the models trained on chat raised 63 (4B) to about 150 (2B) false alarms per 1,000 clean calls, several times their chat rate. The agent data was added only after that test. The traffic types the gateway sees belong in the first plan.
- **Quality:** one judge isn't enough. Cross-family judging with a tie-break corrected 1 label in 8. 
- **Hard negatives:** they're the most important records. Contrast twins were the most frequent correction: 17-19% of them still leaked and another 11-13% became borderline, because the writer removed the key words but kept the context.
- **Label structure:** most label disagreements were on the line between confidential and strictly confidential. That boundary needed its own written rule, and agent runs needed a label per LLM call, not per run.
- **Model errors find label errors:** reviewing what the trained model got wrong found label problems that the judge rounds had missed (33 of 78 errors in the first review).


## Improvements for next time

- **Hand-validate a larger sample:** a stratified sample of several hundred records, reviewed by a person and not only by AI reviewers, with the hard slices (topic negatives, mosaics, twins) oversampled.
- **Plan coverage from the start:** chat and agent traffic in one plan, and longer agent runs. 
- **More difficult allow and leak cases:** the slices where the judges agreed least with the writers (topic negatives 71.5%, mosaics 73%, indirect 74.5%) deserve more and better records. Twins must drop the whole disclosing context, not only the key words.
- **Evaluate the judges before they run:** fixed go criteria and an audited checkpoint before every full judge round, and judge accuracy measured per slice.
- **A third writer family:** the same two families write and judge the data. A third one would reduce shared biases.


## Annex

- Previous blog post: [SenstvyGuard: LLM Gateway to keep sensitive data under control](/2026/12/16/senstvyguard-llm-gateway/)
- Next blog post: [SenstvyGuard: Fine-tuning on a custom sensitive information dataset](/2026/12/22/senstvyguard-fine-tuning/)
- Carlini et al., "Extracting Training Data from Large Language Models", USENIX Security 2021
- Shumailov et al., "AI models collapse when trained on recursively generated data", Nature 2024
- Mistral Vibe CLI: <https://docs.mistral.ai>
