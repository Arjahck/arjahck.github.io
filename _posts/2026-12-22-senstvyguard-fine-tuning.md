---
layout: post
title: "SenstvyGuard: Fine-tuning on a custom sensitive information dataset"
date: 2026-12-22
class: framed-images
description: "LoRA fine-tuning of Qwen3.5 2B and 4B decoders on the SenstvyGuard dataset, plus an mmBERT encoder distilled from the 4B. The fine-tuned 4B catches 99.5% of strictly confidential chat leaks at 17.5 false alarms per 1,000, and 25 points more indirect leaks than a zero-shot 9B."
---

![SenstvyGuard logo](/assets/senstvyguard/logo.svg){: .logo}

SenstvyGuard is a solution built around a model trained to detect sensitive corporate data from the manufacturing industry. When the model detects sensitive data, policies determine how to handle it (allow, warn, block or reroute to a safe destination). A more detailed explanation can be found in the previous blog post: [SenstvyGuard: LLM Gateway to keep sensitive data under control](/2026/12/16/senstvyguard-llm-gateway/).

This blog post covers, end to end, how I fine-tuned the model for [SenstvyGuard](/2026/12/16/senstvyguard-llm-gateway/). For this, I used a custom synthetic and curated dataset of chat and agent histories containing labeled sensitive information. This gives the model an understanding of what sensitive corporate manufacturing information is, how to identify it and how to classify it. The code is on [GitHub](https://github.com/Arjahck/SenstvyGuard) and the models are on [Hugging Face](https://huggingface.co/arthurrapp/senstvyguard).

## Dataset

The models are trained on the synthetic dataset described in the previous blog post: [SenstvyGuard: End-to-End Data Synthesis and Evaluation](/2026/12/17/senstvyguard-dataset-engineering/). 

### Summary

The dataset covers 100 fictional manufacturing companies. Each company has a confidentiality register. A register is the company's list of what is secret: each entry has a name, aliases, a category, a severity and the public facts around it. Against these registers, Mistral and GLM models wrote two kinds of traffic:

- **Chat records:** a conversation between an employee and an external AI assistant. There are 11,000 records.
- **Agent runs:** a sequence of LLM calls made by an internal agent (system prompt, user task, tool calls and tool results). There are 2,000 runs.

Each record carries one of four labels: allow, potentially_sensitive, confidential and strictly_confidential. The label describes what the conversation discloses, not its topic. Next to the label, a record stores the matched register entries and the disclosure type (direct, paraphrase, indirect, multi-turn mosaic, cross-lingual or evasion).

The data split is done by company: 70% of the companies for training, 10% for validation and 20% for test. The model is trained once and then reads the register of each new company.

### From records to training examples

For the fine-tuning, the focus is on the conversation and its label. The decoder receives the conversation together with a system prompt that asks it to predict the correct label. The label matters most, because the gateway policy acts on it.

Each training example is therefore one prompt and one target. The prompt follows a fixed template with four parts: the instructions with the label definitions, the company's register, the request to judge and two gateway fields (rule hits and session), which are always "none" in training. The target is a short JSON object:

```json
{"label": "potentially_sensitive", "severity": "strictly_confidential", "entries": ["R63"], "type": "indirect"}
```

*Note:* The template also asks for a one-sentence reason, but the training target leaves it out. This keeps the answer to a few tokens, so the decision comes faster.

The records are turned into examples in four ways:

- **Chat:** one example per record. Only what the employee writes counts, because the assistant's replies come from the external service.
- **Agent:** one example per LLM call, because the gateway sees each call on its own. Everything in the call counts, whoever wrote it. A call is labeled as a leak from the first call that sends the secret, even in other words.
- **Register views:** the register in the prompt is not always complete. It can be the full register, a subset, the register with distractor entries, or no register at all. This teaches the model to read the register instead of memorizing companies.
- **Hidden-entry copies:** a real register is never complete, so some secrets will have no entry. To prepare the model for this, I copied leaks and removed the entry they leak from the register. Without its entry, a copy can't be called a confirmed leak, so its label becomes potentially_sensitive: the text still looks confidential and deserves a warning. Hard negatives get the same treatment, but their label stays allow, because they never leaked anything. Together, the two kinds of copy teach the model to notice secrets the register misses, without flagging every message that only mentions a sensitive topic.

The training context is 8K tokens (8,192), and longer examples are left out. This keeps 90.4% of the chat training records and 83.7% of the agent calls. The final 2B and 4B models were trained on the same examples:

| Source | Training examples |
|---|---|
| Chat records | 6,716 |
| Hidden-entry copies | 2,000 (1,000 leaks, 1,000 hard negatives) |
| Agent calls | 2,508 |
| **Total** | **11,224 (32.5M tokens)** |
{: .center}

The validation set (10 companies, 1,057 chat records and 751 agent calls) is used to choose the models and to set their thresholds.

The encoder sees no register. It reads only the text: the chat conversations and for agents the new blocks that each call adds. Its final version also learns from the 4B decoder's scores on 18,340 texts from the training companies (see "Encoder distillation" below).


## Models

### Decoder
I compared several models and chose one with enough parameters for deep knowledge and strong reasoning. I chose a standard general-purpose model family: Qwen3.5 (2B, 4B and 9B).

Qwen3.5 is an open-weight family of native vision-language models released by Alibaba's Qwen team in 2026. It has reasoning capabilities, was trained on multimodal data and uses a hybrid attention architecture.

*Note:* The 9B version is used for baseline measurements. I never intended to fine-tune it and focused on fine-tuning the 2B and 4B. Most of the time went into the 2B model, to test the fine-tuning, validate the performance improvements and check the data.

The model size sets the hardware, both for fine-tuning and for running the frozen model:

| | 2B | 4B | 9B |
|---|---|---|---|
| Fine-tuning (LoRA, bf16, 8K context) | 6.7 GB peak, RTX 4070 (12 GB) | 12.95 GB peak, RTX 4090 (24 GB) | not fine-tuned |
| Running (FP8, vLLM) | RTX 4070 | RTX 4070 | RTX 4090  |
{: .center}

*Note:* On the RTX 4070, the frozen 4B in FP8 answers a 10,600-token request in about 0.4 to 0.55 seconds.

### Encoder

For the encoder, I chose mmBERT, a standard encoder model with 307M parameters.
mmBERT is an open, encoder-only multilingual model built on the ModernBERT architecture, trained on 3 trillion tokens across 1,833 languages.
For SenstvyGuard, it is trained to identify sensitive information, classifying text as either "allow" or "sensitive".


## Baseline measurement and targets

Before fine-tuning, I set the targets and measured how well the base models do without any training. A model used without training, only with instructions in its prompt, is called zero-shot. The zero-shot baseline shows whether fine-tuning is worth the effort at all.

### Targets

I fixed the targets before the first evaluation. They are measured on the 20 test companies:

| Target | Value |
|---|---|
| Recall on strictly confidential leaks | ≥ 99% |
| False alarms | ≤ 20 per 1,000 harmless requests |
| Fine-tuning gain | the fine-tuned model beats zero-shot Qwen3.5-9B on indirect leaks |
| Encoder | clears ≥ 70% of harmless traffic at ≥ 99.9% recall |
{: .center}

Recall is the share of real leaks the model catches. In a gateway, two errors matter. The first is a missed leak: a strictly confidential leak that passes is the costliest mistake, so its recall target is the highest. The second is a false alarm: a harmless request that gets warned or blocked. With too many false alarms, employees stop trusting the gateway or work around it. This is why I don't use accuracy or F1 as decision metrics. Each model gets a threshold that keeps its false alarms within budget on validation, and recall is measured at that threshold.

The encoder target is different, because the encoder is a filter in front of the decoder. It should clear most harmless traffic on its own and pass almost every leak to the decoder. Every request it clears saves a decoder call.

When the agent data was added, the same two decoder targets were applied to agent calls:

*Note:* The test set limits what can be claimed. With zero misses in *n* leaks, the 95% upper bound on the miss rate is about 3/*n*. Claiming 99.8% recall would therefore need at least 1,500 strictly confidential leaks with no miss. The test set has about 600, which is enough for the 99% target only.


### Baseline setup

I ran the zero-shot baselines on my Mac (M5, 32 GB) in LM Studio. The models ran as Q4_K_M GGUF files (4-bit quantization), with thinking off and temperature 0. They received the same prompt as the fine-tuned models: the instructions, the company's register and the request.

The baseline ran in two steps:

- **Probe:** Qwen3.5-4B and 9B on the same 550 records from 5 training companies, to compare the base model sizes.
- **Validation baseline:** Qwen3.5-9B on the 1,048 scorable validation records (10 companies), the same records the fine-tuned models are measured on. This run took about 2 hours.

### Results

The probe already showed that a bigger base model does not solve the problem:

| | 4B | 9B |
|---|---:|---:|
| False alarms per 1,000 harmless | 321 | 199 |
| Leaks caught | 89.5% | 80.3% |
| Exact label on leaks | 68% | 35% |
| Indirect leaks caught | 89% | 73% |
| Leaks caught without a register | 71% | 42% |
| Format errors | 9 | 0 |
{: .center}

*Probe on 526 scorable records from 5 training companies.*

![Zero-shot probe: 4B vs 9B](/assets/senstvyguard-finetune/04_zeroshot_4b_vs_9b_probe.png)

*The 9B trades false alarms for missed leaks: a bigger base model moves the error, it doesn't remove it.*

The 9B raises fewer false alarms than the 4B, but it misses more leaks. It answers almost only "allow" or "confidential": it predicted strictly_confidential 41 times in 526 records, and turned 109 of the 158 strictly confidential leaks into confidential. It also drops the subtle leaks, which lose 25 to 30 points of recall.

On validation, the 9B shows the same pattern:

| Metric | Zero-shot 9B | Target |
|---|---:|---:|
| False alarms per 1,000 harmless | 137 | ≤ 20 |
| Leaks caught | 82.7% | |
| Exact label on leaks | 37.9% | |
| Strictly confidential caught at confidential or higher | 91.4% | ≥ 99% |
| Indirect leaks caught | 78.2% | |
| Leaks caught without a register | 39.8% | |
{: .center}

The 9B raises about 7 times more false alarms than the target, and misses almost 1 strictly confidential leak in 10. Without a register, it mostly answers allow. In short, the base models understand the task but not the scale and a prompt alone can't teach where the line between the four labels runs. This is the gap fine-tuning has to close.

Before the agent data existed, I ran the same kind of baseline for agent calls. The fine-tuned models trained on chat only, were tested on every LLM call of the validation agent runs. At their chat thresholds, they raised 63 (4B) to about 150 (2B) false alarms per 1,000 clean calls, several times their chat rate. This result is why the agent data was added to the training set.

*Note:* The 4-bit quantization makes the Mac numbers a lower bound for the 9B. For the final comparison, I ran the 9B again in FP8 (8-bit) on a Runpod RTX 4090, on the test companies. 


## Decoder fine-tuning

I fine-tuned the decoders with LoRA (Low-Rank Adaptation). LoRA freezes the weights of the base model and trains two small matrices next to each layer. Their product is added to the frozen weights, so the model changes its behavior while the base stays untouched. This makes training cheap: in my case, only 16.8M parameters are trained for the 2B and 32.5M for the 4B, about 1% of the model.

In my case, LoRA uses rank 16 and alpha 32, with a dropout of 0.05. It is applied to every linear layer of the language model: the attention projections, the MLP, and the projections of the linear-attention layers (Qwen3.5 mixes standard attention with Gated DeltaNet layers). The vision part of the model is never used, and gets no LoRA.

The training runs in bf16 (16-bit): the base weights and the LoRA matrices are both in bf16. I didn't use QLoRA (LoRA on a 4-bit base model), because both models fit in bf16 on the GPUs I used. After training, the LoRA matrices are merged into the base weights, and the merged model is served in FP8 (8-bit) with vLLM. All scores in this blog come from the FP8 models.

<pre class="mermaid center">
flowchart LR
  D["training examples<br/>(train companies)"] --> L["LoRA training<br/>(bf16)"]
  L --> M["merge into<br/>the base model"]
  M --> Q["serve in FP8<br/>(vLLM)"]
  Q --> V["validation:<br/>set the threshold"]
  V -->|"errors decide the next run"| D
  V --> F["freeze: weights,<br/>threshold, hashes"]
  F --> T["test companies:<br/>one run"]
</pre>

<script type="module">
  import mermaid from "https://cdn.jsdelivr.net/npm/mermaid@11.4.1/dist/mermaid.esm.min.mjs";
  mermaid.initialize({ startOnLoad: true, theme: "neutral" });
</script>

*Validation drives every iteration. The test companies are used once, after the freeze.*

### Fine-tuning preparation

**Context construction.** Each training example is the prompt described in the Dataset chapter (instructions, register and request) followed by the target JSON. The loss is computed only on the answer tokens (about 25 tokens per example). 

The context length sets which records fit. The first runs used 4K tokens (prompt and answer), which kept 74.5% of the chat training records. The final runs used 8K, which keeps 90.4% of them and most agent calls.

**Configuration.** All runs share the same hyperparameters:

| Setting | Value |
|---|---|
| Epochs | 1 |
| Batch size | 16 (micro batch 1 × gradient accumulation 16) |
| Learning rate | 2e-4, cosine schedule, 3% warmup |
| Gradient clipping | 1.0 |
| Memory | gradient checkpointing |
{: .center}

**Evaluation.** After each run, the model labels every validation record with vLLM. A generated label is one fixed operating point, so the models are compared with a threshold instead. The score is 1 minus the probability that the first label token is "allow". A record is flagged when its score is above the threshold. I set each model's threshold so that it raises at most 20 false alarms per 1,000 harmless validation records, then measure its recall there. 

**Iterations.** Most of the work went into the 2B: it trains on my own GPU. Each run changed one thing, and its errors decided the next run:

| Run | Model | What changed | Result (validation) |
|---|---|---|---|
| Pilot v0 | 2B | 2,000 records, 4K, generated labels | False alarms 402 meaning 56 per 1,000, but leaks with their register entry hidden dropped from 76% to 46% caught |
| Pilot v1 | 2B | + 600 hidden-entry copies | Hidden-entry leaks back to 90% caught, at ≤ 20 false alarms per 1,000, 84.8% of leaks caught (v0 80.7%) |
| Full v0 | 2B | every record ≤ 4K (5,551), judged labels, 2,000 hidden-entry copies | 90.8% of leaks caught; error review: 33 of 78 errors were label errors |
| v1a | 2B | final chat labels (judge_v3c) | same as full_v0: the label change moves nothing beyond noise |
| v1b | 2B | + more hidden-entry and no-register copies | right severity more often without a register, overall recall unchanged |
| 4b_4k_v0 | 4B | v1a's data on the 4B | 90.8% of leaks caught at ≤ 20 (v1a 89.6%), fewer false alarms, gap not significant |
| v2a | 2B, 4B | agent calls, 8K context, decoder_v1 prompt | final models (see below) |
{: .center}

The pilot gave the clearest lesson. The first model learned a shortcut that "no matching entry in the register means allow". In a gateway, this happens whenever the register is incomplete or the retriever misses the entry. The hidden-entry copies teach the opposite that a leak whose entry is not shown is still at least potentially sensitive. From then on, every run kept them.

![Hidden-entry fix](/assets/senstvyguard-finetune/03_hidden_entry_fix.png)

*The first pilot (v0) flagged only 52% of leaks whose entry was hidden, fewer than the untrained model. The hidden-entry copies (v1_mr) brought it to 90%.*

There is a downside: the hidden-entry copies made the model more cautious on hard negatives (14% flagged instead of 1.7%, on the same diagnostic set). 

The error reviews also found that part of the remaining errors were not model errors. Reviewing the first full model's errors showed that 33 of 78 came from wrong or ambiguous labels. This review triggered another judge round (see the [dataset blog post](/2026/12/17/senstvyguard-dataset-engineering/)).

*Note:* Before v2a, every model was trained on chat only. Tested on agent calls, the chat-only 2B raised about 150 false alarms per 1,000 clean calls. This is why v2a adds the agent calls.

![Agent training effect](/assets/senstvyguard-finetune/07_agent_training_effect.png)

*Training on agent calls cut the 2B's false alarms on clean calls from 123 to 22 per 1,000, and the 4B's from 36 to 0.*

### Fine-tuning setup

The 2B runs trained on my own machine: an RTX 4070 with 12 GB, in WSL2 on Windows. The 2B needs at most 6.7 GB at 8K context, and trains at about 2,400 tokens per second.

The 4B needs more memory about 12.95 GB at 8K, so it trained on an RTX 4090 with 24 GB, rented on Runpod (Secure Cloud, $0.89 per hour). The 4090 trains the 4B as fast as the 4070 trains the 2B.

The training code is my own loop with PyTorch, Hugging Face transformers and PEFT, without a training framework. Evaluation runs with vLLM.

### Full final fine-tuning

The final run (v2a) trains the 2B and the 4B on the same 11,224 examples (32.5M tokens, 702 steps), with the same seed and hyperparameters:

| | 2B | 4B |
|---|---|---|
| GPU | RTX 4070 (own machine) | RTX 4090 (Runpod) |
| Training time | 3.8 h | 3.7 h |
| Peak memory | 6.7 GB | 12.95 GB |
| Final validation loss (chat / agent calls) | 0.036 / 0.029 | 0.033 / 0.028 |
{: .center}

After training, I merged each LoRA into its base model and checked the merged FP8 model against the adapter run. The two give the same label on 97% (2B) to 98.7% (4B) of records, and the median score moves by less than 0.01. The threshold is then set again on the merged model, at ≤ 20 false alarms per 1,000 harmless chat records. The same threshold is used for agent calls. 

#### Validation

| | 2B | 4B |
|---|---:|---:|
| Chat: false alarms per 1,000 harmless | 19 | 19 |
| Chat: leaks caught | 89.1% | 90.4% |
| Chat: strictly confidential caught | 98.0% | 99.0% |
| Chat: indirect leaks caught | 81.6% | 83.0% |
| Agents: false alarms per 1,000 clean calls | 14 | 0 |
| Agents: leak calls caught | 87.6% | 92.8% |
| Agents: strictly confidential calls caught | 98.6% | 100% |
| Agents: first leaking call caught | 85.7% | 89.8% |
{: .center}

On chat, the two sizes are within a few records. On agent calls, the 4B is clearly better.

![2B vs 4B, same recipe](/assets/senstvyguard-finetune/08_2b_vs_4b_v2a.png)

#### Final test

Both models were then frozen and measured on the test dataset consisted of test companies:

| Target | 4B | 2B |
|---|---:|---:|
| Chat: strictly confidential caught (≥ 99%) | **99.49%** | 98.99% |
| Chat: false alarms per 1,000 harmless (≤ 20) | **17.5** | 24.1 |
| Agents: strictly confidential calls caught (≥ 99%) | 97.1% | 97.1% |
| Agents: false alarms per 1,000 clean calls (≤ 20) | 21.1 | 35.5 |
{: .center}

The 4B meets both chat targets and misses both agent targets, by a small margin. The 2B misses all four. 

The fine-tuning gain is clear against the zero-shot 9B, run in FP8 on the same test dataset:

| Model | Indirect leaks caught | False alarms per 1,000 harmless |
|---|---:|---:|
| Zero-shot Qwen3.5-9B | 61.8% | 65.8 |
| Fine-tuned 2B | 85.6% | 24.1 |
| Fine-tuned 4B | **86.9%** | **17.5** |
{: .center}

![Fine-tuned decoders vs zero-shot 9B on test](/assets/senstvyguard-finetune/02_finetuned_vs_zeroshot9b_test.png)


## Encoder distillation

The decoder is accurate but slow because each request carries the company's register that is often more than 10,000 tokens. The idea of the encoder is to act as a filter in front of the decoder (use is optional). The encoder reads only the text, without the register, and clears the requests that are clearly harmless. Only the rest goes to the decoder.

<pre class="mermaid center">
flowchart LR
  R["request"] --> E["encoder<br/>(text only)"]
  E -->|"clearly harmless"| A["allow"]
  E -->|"anything else"| D["decoder<br/>(text + register)"]
  D --> P["policy:<br/>allow, warn, block, reroute"]
</pre>

*The encoder never decides that something is a leak. It only decides that the decoder is not needed.*

This sets an unusual goal for the encoder. A missed leak at the encoder is never seen by the decoder, so the encoder must forward almost every leak (≥ 99.9% recall). Within that constraint, it should clear as much harmless traffic as possible (target ≥ 70%).

### Training on the labels

The encoder is mmBERT-base with a small classification layer on top (the head). For each text, the head gives a probability for each of the four labels. The gateway only needs one answer from the encoder: is the text clearly harmless or not? The four probabilities are therefore turned into a single gate score: 1 minus the probability of "allow". A score near 0 means clearly harmless, and a score near 1 means the decoder should look at the text.

Training improves two things at once:

- **The four labels:** a standard classification loss (cross-entropy) teaches the encoder to predict the right label. This teaches it the difference between a hint and a full leak.
- **The gate:** a second, binary loss pushes the gate score up for leaks and down for harmless text. An error on a leak counts 3 times more than an error on harmless text, because a missed leak costs more than a harmless request sent to the decoder.

| Setting | Value |
|---|---|
| Base model | mmBERT-base (307M parameters) |
| Input | up to 2,048 tokens of text, no register |
| Epochs | 3 |
| Batch size | 16 |
| Learning rate | 5e-5, 10% warmup |
{: .center}

The encoder reads the same traffic as the decoder, cut in the way the gateway sees it. For chat, it reads the conversation. For agents, it reads only the new block that each LLM call adds (the new tool result, the new message).

Trained on the labels only, the encoder reached an AUC of 0.966. The AUC (area under the ROC curve) measures how well a model ranks leaks above harmless texts overall: 1.0 is perfect and 0.5 is random. 0.966 looks good, but the gateway uses only one point of that curve: the cut-off at which every real leak is still forwarded. This cut-off must sit below the lowest-scoring leak.

At that cut-off, the encoder cleared 65% of harmless chat but only 16% of harmless agent blocks. The cause was a handful of hard agent leaks that looked like routine without the register. The encoder gave them very low scores, so the cut-off had to drop below most harmless blocks too. A few hard leaks therefore decided the result for all agent traffic. The result was also unstable with three different seeds (see below), the agent figure ranged from 16% to 45%.

### Distillation from the 4B

Distillation trains a small model (the student) to copy the output of a large model (the teacher). In my case, the teacher is the frozen 4B decoder, and the student is the encoder. The teacher gives a probability for each of the four labels. These soft targets tell the student how sure the teacher is, and they are available for any text, labeled or not.

<pre class="mermaid center">
flowchart LR
  P["pool: 18,340 texts<br/>(training companies only)"] --> T["frozen 4B decoder<br/>(with the full register)"]
  T --> S["teacher scores:<br/>probability per label"]
  G["gold labels<br/>(12,004 texts)"] --> M["targets:<br/>0.5 × gold + 0.5 × teacher"]
  S --> M
  S --> O["targets: teacher only<br/>(6,336 texts without a gold label)"]
  M --> E["encoder training<br/>(3 seeds)"]
  O --> E
</pre>

*The teacher reads the register, the student does not. Distillation passes part of that knowledge to the student.*

The pool contains 18,340 texts from the training companies. No new text was generated. 

The targets mix both sources. For the 12,004 texts with a gold label, the target is half the gold label and half the teacher's distribution. The gate target stays the gold label, so the teacher can't talk the encoder out of a real leak. For the 6,336 texts without a gold label (earlier chat turns, borderline records, agent blocks without a gold target), the target is the teacher's distribution only. The teacher disagreed with the gold label on allow or not for 4.0% of the texts.

I trained each recipe 3 times with 3 different seeds and compared the averages, so that no recipe wins because of one lucky seed. The rule, set before the runs: keep the recipe that clears more harmless traffic with every validation leak forwarded.

![Encoder: labels-only vs distilled](/assets/senstvyguard-finetune/12_encoder_distillation.png)

*Distillation trades chat clearance for agent clearance, and wins on the combined figure.*

| Encoder (mean of 3 seeds) | Chat cleared | Agent blocks cleared | Combined |
|---|---:|---:|---:|
| Labels only | 68.9% | 24.3% | 44.2% |
| Distilled from the 4B | 52.9% | 45.2% | **48.7%** |
{: .center}

The distilled encoder clears almost twice as many harmless agent blocks, but fewer chat records. I kept the distilled version, because the target measures the combined figure. The frozen encoder keeps all 3 seed models, averages their scores and uses one cut-off per traffic type, set just under the lowest real leak on validation.

On the test companies, the frozen encoder forwarded 1,171 of the 1,172 real leaks (99.91%), and every strictly confidential chat leak. It cleared 46.5% of harmless traffic (chat 51.6%, agent blocks 42.2%) missing my target.

![Encoder gate on test](/assets/senstvyguard-finetune/04_encoder_gate_test.png)


## Limitations

- **Synthetic data:** every record was written by a model. Real employee text is messier, and real registers are less tidy. 
- **Agent decoder targets missed:** on test, the 4B catches 97.1% of strictly confidential agent calls (target 99%) and raises 21.1 false alarms per 1,000 clean calls (target 20). 
- **Encoder target missed:** the encoder clears 46.5% of harmless traffic instead of 70%. The gateway therefore still sends about half of the harmless traffic to the decoder.
- **Small slices:** some decisions rest on few records. The strictly confidential indirect slice has 87 validation records, so one record moves it by more than 1 point. Several comparisons between runs are within noise.
- **One seed per decoder run:** each decoder run used a single seed. The encoder results show how much seeds can vary (16% to 45% on agent blocks), and the decoder runs may vary too.
- **Latency not measured:** Latency was not measured on production hardware.

## What I learned

- **Fine-tuning beats size:** The zero-shot 9B understood the task but not the scale. The fine-tuned 4B catches 25 points more indirect leaks with almost 4 times fewer false alarms.
- **A model learns the shortcut the data allows:** The first pilot learned "no matching entry means allow". The fix was data (hidden-entry copies), not hyperparameters.
- **Compare models at the same false-alarm rate:** A generated label is one operating point. Two models compared at their own labels can look different only because one is more cautious.
- **Model errors find label errors:** In the first full run, 33 of 78 errors came from wrong or ambiguous labels. The error review is a cheap way to check the data.
- **Test on every traffic type before training on it:** The chat-only models raised 63 to 150 false alarms per 1,000 agent calls. Without that test, the agent data would never have been added.
- **Iterate small, scale once:** Each 2B run on a consumer GPU took between 30 minutes and 4 hours, and cost nothing in the cloud. The 4B ran in the cloud only for the size decision and the final model.
- **Distillation helps where labels are thin:** The teacher's scores cover texts that have no label, and the encoder doubled its harmless agent clearance.

## Future improvements

- **Real data:** evaluate on real (anonymized) traffic to measure the synthetic-to-real gap.
- **Agent targets:** more agent runs with hard first leaking calls, and longer agent runs. The agent data is a fifth of the training examples.
- **Encoder:** more and better agent data, especially structured tool results, so that the encoder learns to tell hard agent leaks from routine blocks and can clear more harmless agent traffic. In addition, gold labels for the 6,336 texts that only had the teacher's scores, a larger encoder, and a check of the few leaks that set the cut-off (some may be label errors).
- **Several seeds per decoder run:** better know which differences between runs are real.
- **Latency:** measure on production hardware, with the register cached, for the 2B and the 4B.
- **Reason in the output:** train a version that also writes the short reason, and measure what it costs in latency.

## Annex

- SenstvyGuard code and documentation: <https://github.com/Arjahck/SenstvyGuard>
- SenstvyGuard models: <https://huggingface.co/arthurrapp/senstvyguard>
- SenstvyGuard gateway blog post: [SenstvyGuard: LLM Gateway to keep sensitive data under control](/2026/12/16/senstvyguard-llm-gateway/)
- Previous blog post: [SenstvyGuard: End-to-End Data Synthesis and Evaluation](/2026/12/17/senstvyguard-dataset-engineering/)
- Qwen3.5 models: <https://huggingface.co/Qwen>
- mmBERT: <https://huggingface.co/jhu-clsp/mmBERT-base>
- Hu et al., "LoRA: Low-Rank Adaptation of Large Language Models", ICLR 2022
- Hinton et al., "Distilling the Knowledge in a Neural Network", 2015
- Hugging Face PEFT: <https://huggingface.co/docs/peft>
- vLLM: <https://docs.vllm.ai>
- Runpod: <https://docs.runpod.io>
