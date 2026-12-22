---
layout: post
title: "SenstvyGuard: LLM Gateway to keep sensitive data under control"
date: 2026-12-16
class: framed-images
description: "A LiteLLM plug-in that checks every request against a company's register of sensitive data with a fine-tuned 4B model. It catches 99.5% of strictly confidential leaks in chat with 16 false alarms per 1,000 harmless chats; a 9B model without fine-tuning caught 71.8% of all leaks."
---

![SenstvyGuard logo](/assets/senstvyguard/logo.svg){: .logo}

## The problem
{: .tight}

During my studies, which focused on cybersecurity, one of the critical areas that always came up was data security, an important part of the larger cybersecurity domain. When I started working professionally, I also worked in many environments where the focus was on implementing data security solutions.

In the last few years, with the shift that artificial intelligence brought to security, there has been a lot of new discussion around data security on how to keep data from being used in large language models, and how to use large language models to protect data at rest or in transit. When I analyzed the market, there didn't seem to be many solutions optimized to really detect and understand sensitive data.

Furthermore, I was looking for a problem that would let me learn about dataset engineering and model fine-tuning. For this reason, the idea came up to build a data security solution that detects sensitive data in LLM use cases with a fine-tuned model.

## The idea
{: .tight}

To solve this sub-problem (data loss prevention for sensitive data in LLM traffic) of the broader problem I've just described, I thought about training a model that understands sensitive data from the manufacturing industry and can be hosted wherever necessary. Fine-tuning gives the model a sense of what sensitive data means for a specific industry, and also teaches it to use a register to detect sensitive data properly.

The benefit of this approach is that LLM traffic is highly unpredictable because sensitive data can be phrased and sent to the models in many ways and shapes. This makes it harder to detect, and requires a setup that deeply understands what sensitive data is.

The natural application for this first model is to package it into a service. I decided to create a service that can be used as a plug-in in LiteLLM. I picked LiteLLM because it's the gateway I saw most often in the environments I worked in.


## Architecture

As mentioned above, the initial idea is a service that can be an add-on to a gateway or proxy. An LLM gateway is a single entry point that all of a company's requests to AI models go through, whatever app or tool sends them. The version described in this blog post is a plug-in for LiteLLM, a widely used open-source gateway. The gateway receives every request, asks SenstvyGuard what to do with it and carries out the answer. 

![SenstvyGuard architecture](/assets/senstvyguard/08_architecture.png)

### Components

- **Gateway plugin:** a small add-on in LiteLLM. It asks SenstvyGuard about each request and carries out the answer.
- **Decision service:** the core of SenstvyGuard. It checks each request in four steps and keeps a log of its decisions. It understands the request formats of OpenAI and Anthropic, so it works for chat apps, coding assistants and AI agents alike.
- **Two models:** a small fast model (the encoder) that filters out clearly harmless requests, and a larger accurate model (the decoder) that reads the harmful request against the company's register. 
- **Admin UI:** a web interface to manage the register, the rules and the agents, and to review decisions.

*Note:* The register is the company's list of what sensitive information is.

### The decision pipeline

The process starts when the plugin sends the request to the decision service. The request then goes through four steps:

1. **Rules:** look for the exact names and code names of registered secrets, and for passwords and API keys.
2. **Encoder:** a quick filter. Requests that are clearly harmless stop here, and only the rest go on to the more expensive decoder.
3. **Decoder:** reads the request together with the register and decides whether it leaks something, how serious it is and which entries are involved.
4. **Policy:** fixed rules, that turn the result into one action: allow, warn, route, or block.

Finally, the service remembers the decision for the rest of the conversation. Once a conversation has been blocked or rerouted, it stays that way.

### Agent traffic

Agents send their whole history with every request, so SenstvyGuard checks only what's new in each request. When an agent run is rerouted to the safe model in the middle of its task, the plugin also makes sure the new model doesn't repeat an action that was already done e.g. sending the same email twice.


## Models & Results

###  Two models

- **Encoder:** a classifier model (mmBERT, 307 million parameters) that never sees the register and only decides whether a request is clearly harmless. Its job is to reduce latency and work by sparing the decoder as much harmless traffic as possible.
- **Decoder:** a language model (Qwen3.5, 4 billion parameters), fine-tuned on synthetic data (Dataset blog: [SenstvyGuard: End-to-End Data Synthesis and Evaluation](/2026/12/17/senstvyguard-dataset-engineering/)). It reads the company's register together with the request and answers with a label (allow, potentially sensitive, confidential or strictly confidential) and the exact entries that leak.


### Results

The table compares the 4B decoder alone with the full setup (encoder + decoder):

| | Decoder only | Encoder + decoder | Target |
|---|---:|---:|---:|
| Strictly confidential leaks caught (chat) | 99.5% | 99.5% | ≥ 99% |
| False alarms per 1,000 harmless chats | 18 | 16 | ≤ 20 |
| All leaks caught (chat) | 93.9% | 93.8% | |
| Strictly confidential agent calls caught | 97.1% | 92.4% | ≥ 99% |
| Agent runs with a strictly confidential leak stopped | 100% | 100% | ≥ 99%|
| False alarms per 1,000 harmless agent calls | 21 | 20 | ≤ 20 |
| Harmless traffic the decoder never has to read | 0% | 52% (chat), 40% (agent) | |
{: .center}

 For chat, both targets are met. For agents the targets are narrowly missed, but every agent run with a strictly confidential leak was still stopped at some point. The encoder lowers the per-call numbers for agents because it skips later calls whose new content looks harmless. 

For comparison, a bigger model without fine-tuning (Qwen3.5 9B) caught only 71.8% of all leaks and raised 66 false alarms per 1,000 harmless chats. This proves that fine-tuning here actually paid off.

### Latency

On the RTX 4070, a decision takes about 0.5 second, and 2-9 seconds for 4 simultaneous requests. With the encoder on the processor, it took about 1.1 seconds. In a small setup, the encoder saves work on the graphics card and not time.

*Note:* The detailed results, with every slice and the training runs behind them, are in the fine-tuning blog post: [SenstvyGuard: Fine-tuning on a custom sensitive information dataset](/2026/12/22/senstvyguard-fine-tuning/).


## Interface

The UI of SenstvyGuard is built for operational teams. The looks are based on the open-source design system of the Oxide web console. 

The UI has five pages:
- **Overview:** number of requests rerouted or blocked by the encoder or decoder.
- **Decisions:** the list of decisions (agent & chat) and drill-down: what happened, each step of the pipeline, the policy steps, and evidence.
- **Register:** the custom user specific sensitive information entries. A whole register can be imported as a YAML file.
- **Policy:** what can be configured: routing, actions, traffic type, action mode, evidence.
- **Agents:** the registered agents, with owner, purpose, tools, results.

![Register entry](/assets/senstvyguard/screenshots/05_register_entry_light.png)
*Editing a register entry: its code names for the rules, its description for the decoder, and where it may be sent and who may see it for the policy.*

![Policy](/assets/senstvyguard/screenshots/06_policy_light.png)
*The policy page: the safe model, the action for each case, fail-closed, the mode per traffic type and the evidence setting.*

![Agents](/assets/senstvyguard/screenshots/08_agents_light.png)
*The agent registry: owner, tools, tools with side effects and what happens when a run is flagged.*

![Decision drill-down](/assets/senstvyguard/screenshots/10_decision_agent_light.png)
*A blocked agent request: what was leaked, how each step scored it, and which policy rule blocked it. The request text itself is only shown on demand, and every view is logged.*

More details on every setting are in the [project documentation on GitHub](https://github.com/Arjahck/SenstvyGuard).


## Deployment

The full deployment has five parts: the gateway (LiteLLM with its database), the decision service with the admin UI, the encoder and the decoder. Only the decoder needs a graphics card. The table below is my estimate of the minimum, based on my setup:

| Part | Minimum (estimate) |
|---|---|
| Decoder (4B, served by vLLM) |  12 GB of graphics memory. <br>Tested on an RTX 4070 with up to 4 requests at the same time |
| Encoder (3 small models) | about 4 GB of memory. Uses up to 4 cores while it scores a request (fewer work, more slowly) |
| Decision service and admin UI | 1 to 2 cores, 1 GB of memory |
| LiteLLM and its database (Postgres) | 2 cores, 2 to 4 GB of memory |
{: .center}

In total, one machine with a 12 GB NVIDIA graphics card, 8 cores, 16 GB of memory and about 40 GB of disk (models and software) can run everything. 

*Note:* The decision service needs no internet access. Only the gateway talks to the external AI providers.

Code & further information: <https://github.com/Arjahck/SenstvyGuard>

Models: <https://huggingface.co/arthurrapp/senstvyguard>


## Limitations

- **Synthetic data only:** the models were trained and tested on fictional companies. Real employee text is messier, so the results are an upper bound until the system sees real traffic.
- **Agent targets missed:** for agents, both targets were narrowly missed, and the encoder cleared less harmless traffic than planned.
- **Not production-tested:** the demo uses mock answers instead of real AI providers, and the system hasn't been tested against deliberate evasion.
- **Not built yet:** pseudonymization, very long agent requests (they're blocked for now), and registers with more than about 150 entries.


## What I learned

- **Fine-tuning beats size:** a fine-tuned 4B model clearly beat a twice as large model without fine-tuning.
- **The policy matters as much as the model:** what happens after a flag (reroute or block) decides whether people can keep working.
- **Agents are different:** I first treated agents like chat, and only realized when the first agent tests came in that they resend everything and act on their own. They need their own data, checks and rules.
- **Test the deployed system, not only the model:** replaying the evaluation through the gateway showed that it gives the same answers as in testing.


## Future improvements

- **Real traffic:** a pilot with real providers and real employee requests.
- **Further agent call training:** Finetune with a larger agent call dataset.
- **Pseudonymization:** replace the secret with a placeholder instead of rerouting or blocking.
- **More entry points:** an add-on for company web proxies, to also cover public chat websites.
- **A faster encoder:** one smaller model instead of three, so it pays off in small setups too.



## Annex

- Dataset blog post: [SenstvyGuard: End-to-End Data Synthesis and Evaluation](/2026/12/17/senstvyguard-dataset-engineering/)
- Fine-tuning blog post: [SenstvyGuard: Fine-tuning on a custom sensitive information dataset](/2026/12/22/senstvyguard-fine-tuning/)
- SenstvyGuard code and documentation: <https://github.com/Arjahck/SenstvyGuard>
- SenstvyGuard models: <https://huggingface.co/arthurrapp/senstvyguard>
- LiteLLM: <https://docs.litellm.ai>
- vLLM: <https://docs.vllm.ai>
- Qwen3.5 models: <https://huggingface.co/Qwen>
- mmBERT: <https://huggingface.co/jhu-clsp/mmBERT-base>
- Oxide design system: <https://github.com/oxidecomputer/design-system>
