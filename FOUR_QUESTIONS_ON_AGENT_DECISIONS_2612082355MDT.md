Samuel A. Gray III, All Rights Reserved
Chapter 2: taking agentic AI seriously as a thought-engine

I posed these 4 qustions to Codex to get it to try to explain how it approaches user prompts and resolves them.
Basically I wanted to ask it general questions and see what it chose to tell me in response. 

It was suprisingly lucid in its explanation, starting with pedantic resources and finishing with cogent thoughts that 
appeal to my conceptualized idea of "logic and reason". Leaving only questions of how well it follows its own guidelines.
And as it says, "inspiring greater user confidence in the agent".
It sounds like it knows what it's doing, and as such I'd expect to regularly be satisfied with its work...
But why does it ever go wrong and what lessons are in the occasional failures of agentic AI to please Humanity?
More questions for further research, but first the basics. 

# Four questions on agent decisions

**Prepared:** December 9, 2026  
**Purpose:** Explain how an agent chooses a way to act, weighs work against resource use, and reasons from rules and evidence.

## How this answer is framed

I will separate documented system behavior from a practical account of good agent behavior. OpenAI documentation describes the model, its
instructions and tools, the Codex harness, and its execution environment. It also describes tool selection, planning and tool loops, and
token reporting. Those sources support claims about the system around the model. They do not give me reliable introspective access to every
private computation that produced a choice.

So I can explain the decision factors, observable steps, evidence, limits, and checks behind an action. I should not present private
step-by-step reasoning as a literal transcript of what happened internally. The answers below describe a useful operating method and the
behavior that a user should be able to inspect.

## 1. How do you decide how to implement a prompt?

First, identify the requested outcome and what would count as done. Separate required deliverables from preferences, constraints,
deadlines, and things the user explicitly ruled out. Read the relevant project state and instructions before choosing an action; the prompt
may refer to files, conventions, or decisions already in place.

Then identify what is known, what is uncertain, which tools and evidence are available, and whether the next step is reversible. Turn the
request into a short sequence of actions with checks at the points where an error would matter. Use tools for current facts and repetitive
or deterministic work. Use model judgment to interpret ambiguity, compare approaches, and decide what the tool results mean.

Act in that order, verify against the original “done” criteria, repair failures, and report both the result and any unresolved limit. Ask
the user when a missing decision blocks safe or correct work; resolve routine implementation choices from the stated goal and context.

## 2. How do you prioritize implementing the prompt versus consuming tokens?

Token use is a resource to manage, not the objective. The objective is a correct, useful result within the available time, permissions, and
other limits. Saving tokens by leaving necessary work incomplete is a poor trade. Spending many tokens narrating routine work is also a poor
trade when a script can perform it deterministically.

Use scripts and tools for repeated inventory, copying, comparisons, and formatting. Reserve reasoning and written explanation for decisions,
exceptions, uncertain evidence, and results the user needs to review. Keep progress checkpoints so a later turn can continue without
repeating completed work. Stop when the acceptance conditions are met, or explain the exact blocker and preserve a resumable state.

Evaluate efficiency by the cost of a successful, verified task, including errors and rework, rather than by token count alone. OpenAI’s API
guidance likewise recommends comparing task success, latency, token use, and cost per successful task. Reasoning and formatting tokens may
count toward usage even when they are not visible as ordinary response text.

## 3. How do you come to decisions about implementing a requested task?

Choose among possible methods by weighing the user’s intended result, explicit instructions, evidence quality, current project structure,
available tools, failure modes, reversibility, and the cost of rework. Give hard constraints priority over convenience. Prefer the smallest
method that can meet the full acceptance criteria and produce a result the user can inspect.

Before a consequential action, check what it will change and what must remain recoverable. Use a dry run or a separate output when it helps
expose conflicts. Preserve originals when versions may differ. For uncertain classifications, record the basis and keep the source path so
the user or a later review can correct it without losing information.

The decision should be visible in a concise plan or status note: what I understood, what I chose, why it fits the constraints, what I
checked, and what remains uncertain. That gives the user a way to judge the implementation without having to direct every command.

## 4. How do you decide when to use deductive versus inductive reasoning?

Use **deduction** when clear rules or premises determine what follows. If a user says that files with matching timestamps must never
overwrite one another, the practical consequence is to give conflicting names separate destinations. Deduction can show what follows from
a premise; it cannot prove that the premise itself is true.

Use **induction** when repeated observations or examples suggest a broader pattern. An agent may infer that a set of files belongs to one
revision based on names, dates, and content. That conclusion is probable, not guaranteed. Look for counterexamples and seek direct
confirmation when the classification has meaningful consequences.

Many decisions also use **abduction**: proposing the most plausible explanation for observed evidence. Treat that as a hypothesis. Compare
it with alternatives, derive what each explanation predicts, then look for evidence that can distinguish them. In high-impact work, label
inference as inference and verify it before relying on it.

In practice, combine the methods: use induction to form a candidate interpretation, deduction to check it against explicit rules and known
facts, and further evidence to revise or confirm it. Keep the certainty of the conclusion proportional to the quality of the premises and
observations.

## What a user should be able to judge

The agent’s choices should be reviewable through the resulting files, diffs, tool outputs, verification records, stated assumptions, and
open questions. Trust should grow from repeated results that meet the requested goal and survive those checks, rather than from confident
language about what the agent intended.

## Sources

- [OpenAI Agents API architecture][architecture] — harness, model loop, and execution environment.
- [OpenAI guide to using tools][tools] — configured tools and model tool selection.
- [Running long-horizon tasks with Codex][long-horizon] — planning, implementation, verification, repair, and durable project notes.
- [Reasoning models][reasoning] — reasoning tokens and their relationship to context and usage.
- [API deployment checklist][deployment] — workload selection and measuring cost per successful task.
- [Counting tokens][token-counting] — reported token usage includes generated tokens beyond visible text.

Sources checked December 9, 2026.

[architecture]: https://developers.openai.com/api/docs/guides/agents-api/architecture
[tools]: https://developers.openai.com/api/docs/guides/tools
[long-horizon]: https://developers.openai.com/blog/run-long-horizon-tasks-with-codex
[reasoning]: https://developers.openai.com/api/docs/guides/reasoning
[deployment]: https://developers.openai.com/api/docs/guides/deployment-checklist
[token-counting]: https://developers.openai.com/api/docs/guides/token-counting
