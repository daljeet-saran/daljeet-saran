# Daljeet Saran

Founder and Principal of **[Motif Platforms](https://github.com/motifplatforms)**. Ex-BCG Partner. I build
the exercises, graders and benchmarks that show whether AI agents can do real knowledge work: the decks, memos and
models that a client actually opens. I also run Motif on agents, and I write most of the code myself.

## Agents in production

Motif runs day to day on a small fleet of agents I designed and operate. These aren't demos. They post receipts in Slack every day.

| Agent or system | What it does |
|---|---|
| **claude-motifplatforms** | Claude as a Slack bot: scheduled research, opportunity scans, RFP analysis, deck and memo builds, and a receipt on every run, including empty or failed ones |
| **ChatGPT-motifplatforms** | ChatGPT as a second Slack bot: owns daily priorities, reviews Claude's drafts as judge and critic, and hands work back through a written contract |
| **Astra** | Motif's back office: sales pipeline, delivery, accomplishments log. Agents propose, the owner approves, and every change lands in a hash-chained audit log |
| **Pulse** | Client-facing reporting site, home of the Frontier Labs hiring and research map |

How it is designed, run and measured, including the failures: **[Agents that do real work](https://www.motifplatforms.com/insights/how-to-design-ai-agents?utm_source=github&utm_medium=profile&utm_campaign=daljeet)** (three parts, templates in [agents-that-do-real-work](https://github.com/motifplatforms/agents-that-do-real-work)).

## Open source

| Repo | What it is |
|---|---|
| [**aspera-grader-kit**](https://github.com/motifplatforms/aspera-grader-kit) | Grade the Office files agents produce, not the transcript: docx/pptx/xlsx inspectors, checks that explain themselves, a JSON rubric and a worked example |
| [**mosaic-benchmarks**](https://github.com/motifplatforms/mosaic-benchmarks) | Headline results from Mosaic, our benchmark of agents on real business deliverables. First wave: 55 PowerPoint runs across three Claude models |
| [**agents-that-do-real-work**](https://github.com/motifplatforms/agents-that-do-real-work) | Instruction contract, handoff request, run receipt, check layers and autonomy ladder for running agents in production |
| [**agent-ops-kit**](https://github.com/motifplatforms/agent-ops-kit) | The operating layer for about 20 scheduled Claude and ChatGPT jobs: daily status record, coverage audit, decision requests, cloud task lessons |
| [**frontier-labs-map**](https://github.com/motifplatforms/frontier-labs-map) | Method notes for a daily tracker of hiring at AI labs: 248 job boards, counting rules, 14 lessons. Data snapshot to follow |
| [**teaching-machines-to-do-real-work**](https://github.com/motifplatforms/teaching-machines-to-do-real-work) | Checklists and whiteboards for exercise design, grader audits and expert review in agent post-training |
| [**motif-skills**](https://github.com/motifplatforms/motif-skills) | 19 consulting skills for Claude and ChatGPT: writing standard and AI-writing detector, deliverable QA and grader, due diligence, valuation, modeling, GTM, strategy. Installs as a Claude plugin |
| [**motif-company-360view**](https://github.com/motifplatforms/motif-company-360view) | Skills for 360-degree company research, in Claude and ChatGPT versions |

Next up: an agent ops kit for running Claude and ChatGPT side by side in Slack, a frontier labs hiring and research map, and a back-office pattern template.

## What I'm building

| Area | What it is | Stack |
|---|---|---|
| **Agent evaluation (Aspera)** | Harness that runs knowledge-work agents and grades their output: exercise design, answer keys, rubric graders, blind judging | Python |
| **Benchmarks (Mosaic)** | Benchmark site for AI on real business tasks | JavaScript, serverless |
| **Agent operations** | Two-agent Slack operating model with contracts, handoffs, receipts and scheduled runs | Claude, ChatGPT, Slack, MCP |
| **Operations platform (Astra)** | Command center for pipeline, delivery and the opportunity agent | JavaScript, Supabase, Vercel |
| **Pulse** | Client-facing reporting and research site | JavaScript, Vercel |
| **motifplatforms.com** | Company site with a CMS-driven insights engine | Next.js, TypeScript, Sanity, Supabase, Vercel |

Client and internal work stays in private repos. The green squares are real work.

## How I work

- I build with AI agents as collaborators: I write the spec, the agent drafts, I review and ship.
- Evaluation first. If you can't grade it, you can't improve it.
- Grade the artifact the client opens, never only the chat.
- Agents propose, people approve. Every run leaves a receipt.

## Working with Motif

If you're weighing agent, evaluation or AI operations work for your team:

- [Two ways to start](https://www.motifplatforms.com/agents?utm_source=github&utm_medium=profile&utm_campaign=daljeet): a 4-week agent operations setup or a 3-week evaluation sprint
- [Book a 30-minute call](https://calendly.com/daljeet-saran?utm_source=github&utm_medium=profile&utm_campaign=daljeet)
- [Case studies](https://www.motifplatforms.com/clientimpact?utm_source=github&utm_medium=profile&utm_campaign=daljeet), including an [AI model evaluation framework](https://www.motifplatforms.com/clientimpact#ai-model-evaluation-framework) and [model refinement for a frontier AI lab](https://www.motifplatforms.com/clientimpact#frontier-ai-lab-model-refinement)
- Email [dsaran@motifplatforms.com](mailto:dsaran@motifplatforms.com?subject=Found%20you%20on%20GitHub)

## Writing

**Agents that do real work**: designing, running and measuring AI agents in production.

1. [How to design AI agents: five decisions that outlast a particular model](https://www.motifplatforms.com/insights/how-to-design-ai-agents?utm_source=github&utm_medium=profile&utm_campaign=daljeet)
2. [AI agents in production: one Slack, two agents, three pictures](https://www.motifplatforms.com/insights/ai-agents-in-production-claude-chatgpt-slack?utm_source=github&utm_medium=profile&utm_campaign=daljeet)
3. [How to measure AI agents and decide when they can act alone](https://www.motifplatforms.com/insights/how-to-measure-ai-agents?utm_source=github&utm_medium=profile&utm_campaign=daljeet)

**Teaching machines to do real work**: post-training data, exercises, graders and evaluation for knowledge-work agents.

1. [Reward hacking explained: how one bad grader teaches AI a thousand bad lessons](https://www.motifplatforms.com/insights/reward-hacking-explained-one-bad-grader?utm_source=github&utm_medium=profile&utm_campaign=daljeet)
2. [How to design training exercises for AI agents](https://www.motifplatforms.com/insights/how-to-design-training-exercises-for-ai-agents?utm_source=github&utm_medium=profile&utm_campaign=daljeet)
3. [Ten ways a grader lies in AI post-training: rubrics, answer keys and judges](https://www.motifplatforms.com/insights/ten-ways-an-ai-grader-lies?utm_source=github&utm_medium=profile&utm_campaign=daljeet)
4. [The correct-looking file: why AI agents fail and what experts offer](https://www.motifplatforms.com/insights/why-ai-agents-fail-at-spreadsheets-decks-documents?utm_source=github&utm_medium=profile&utm_campaign=daljeet)

Also on [Substack](https://motifplatforms.substack.com) and [LinkedIn](https://www.linkedin.com/in/daljeet-saran).

**Contact:** [dsaran@motifplatforms.com](mailto:dsaran@motifplatforms.com) · [LinkedIn](https://www.linkedin.com/in/daljeet-saran) · [motifplatforms.com](https://www.motifplatforms.com/about/founder?utm_source=github&utm_medium=profile&utm_campaign=daljeet)
