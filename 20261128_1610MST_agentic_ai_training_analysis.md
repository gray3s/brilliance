Author: Samuel A. Gray III, All rights reserved | Timestamp: 2026-11-28 16:15 MST

# How to train on agentic AI: analysis and recommendations

**Prepared:** 2026-11-28 16:10 MST  
**Project:** Agentic AI Training  
**Source text timestamp:** 2026-11-28 15:15 MDT (as supplied)

Note that this analysis (by Codex) does not include the original prompt block so I will include it here: 
20261128 1515MDT
How to overcome an innate fear of digital technology and bond constructively with an agentic AI agent that you trust.

Everyone has a range of fears from primeval to cerebral. Just as they will demonstrate a fear of agentic AI 
from First Contact to Acceptance & Trust. If the neophyte is forcibly introduced to something in a way which minimized their control 
of the introduction & maximizes their consequence from the introduction, then they are likely to respond negatively, 
building on their previous suspicions of earlier forced & negative interactions.

Thus the wise technophobe learns to learn & adapt to new tech in a conservative, gentle, low-risk "reward over risk" manner.

The wise "engineering manager" does not bind the limbs & tape the mouths of their employees and throw them into the agentic AI pool 
over the safety-rail.

The necessary intermediate steps to be taken are the decision of the software-developers who know that their management 
wants them to adopt, and hopefully adapt, to agentic AI technology.

But said management should develop a training-program to ease & accelerate that adoption.

For those who continue to fear agentic AI:
How much engineering-management experience did you have when you decided to promote your software-development experience 
as a suitable background for agentic AI use?

In my opinion QA for agentic AI-based development & production should start & end with the following prompt:

"Are you sure that you have not made any logical or factual errors in your work so far? 
If not, make 'basic QA' start with the "one table" question.

Start the QA table by listing the type of potential error for which you suspect that the probability of your error is nonzero. 
Add a new line for each unverified assumption and/or logical inference. List the associated estimated error probability 
to the right of each line in a third column labeled "Perr". To the right of that column, for each Perr, on a line-by-line basis, 
indicate the possible sources of error that contribute to each Perr in a Bayesian manner.

Finally for the table label, calculate Ptoterr using Bayes Theorem and display Ptoterr in the table label along with the project name, 
project prompt-input+output response zip-file name and timestamp with the timestamp to the nearest second in local time".

Keep repeating that basic QA prompt using the set of previous responses as input to the next basic QA iteration, 
until Ptoterr settles to a long-term value.

This will allow the user to identify & examine their own "hallucinatations" independently before they accuse it of AIH & AI Translation Error.

The above is an attempt to formulate a solution for my DTA/DTE hypothesis in a practical manner for you (Codex) 
to use to perform basic QA (BQA) on your work, instead of evaluating your work according to your own procedure.

Short vibecoding summary:
1: Tell your agentic AI agent what you want.
2: Ask it what it needs from you to give you what you want.
3: Give it what you think that it needs from you.
4: Make it do BQA on what it has prepared to return to you.

This avoids two major problems with "basic vibecoding":
-Arguing with the agent about the project...
-Not understanding why it has developed and validated what it has returned.

You can then have your opinions, the agent will have its opinions. 
The vibecoder can then either functionally disagree, update the prompt version & data & resubmit...
or come to a compromise.
Recursion solves all problems.
Especially the problem of the vibecoder and/or their management demanding exactly what they want out of the agentic AI agent.

Now I need you/Codex/your favorite agentic-AI agent to re-review the above updated form of BQA procedure statement 
& update the following analyis based on this current formation of the BQA procedure.


## Analysis and recommendations

*Codex’s review of Samuel Gray’s revised BQA procedure · November 29, 2026*

### From first contact to trust

The opening asks what someone learns from a first encounter with an AI agent. A developer who must use a new tool on a live assignment
and answer for its mistakes has a practical reason to hesitate. Give that developer control over the first task, the ability to inspect
the result, and a way to reject it. Then an error can teach them where the agent needs supervision at a cost they agreed to bear.

Samuel gives management and developers different jobs. Management provides practice time and makes early mistakes inexpensive.
Developers choose a useful first task and decide what would persuade them to trust the result. The question about management experience
raises a concrete test for the person leading the rollout: can a participant decline an agent’s answer and still complete the assignment?

### What changes when the agent does the review

In Samuel’s four-step sequence, the learner chooses the outcome, asks what the agent needs, provides the available material, and requires
the agent to perform Basic QA (BQA) on its own answer. Step four gives the learner something specific to challenge. If the agent says a
result meets the request, it must identify which part of the request it relied on, what it inferred, and what evidence could overturn it.

Consider the learner’s question, “How much do I still owe on these three invoices?” The agent’s first job is to do the accounting.
On the buyer’s side, check the vendor entries in accounts payable as of the requested date. Match payments and credits to the invoices.
In a practice set with invoices for $100, $80 and $20, a $40 payment applied to the first and a $10 credit applied to the second leave
open balances of $60, $70 and $20. The learner owes $150 on those invoices. The invoice amounts alone establish $200 billed.

Two different errors could lead an agent to report $200. “No payment was posted” is a factual claim that the ledger can settle.
“An invoice was issued, therefore its full amount is still owed” is a faulty inference. The partially paid first invoice supplies a
counterexample. The agent can investigate both before asking the learner for anything. If the authorized records lack payment history,
the remaining request is specific: the entries for this vendor through the reporting date. The learner can then see why they matter.
[Reference for applying vendor payments and credits][ledger]

### What the learner should see in a BQA table

Review the agent’s own work against the objective the learner set. Give each distinct suspected error a row. Name its factual or logical
type, identify the exact assumption or inference, and put `Perr` in column three. For a component requirement, `Perr` is the estimated
probability that the component is unmet in the version under review. Record the evidence and the result of the check to its right.
Mark subjective estimates as such. A row can also record that the evidence settled the question or that a numerical estimate is unavailable.

Correct the work wherever the evidence settles an error. Show the correction so the learner can tell what changed. If one mistake caused
another, link the rows and recheck the affected conclusion. Label the table with the project, input/output archive name when available,
local timestamp to the second and `Ptoterr`. That ties the review to the version the learner actually sees.

### How the objective determines Ptoterr

Start with the learner’s definition of success. For each component requirement Aᵢ, ask when changing it would change the outcome.
Identify prerequisites, alternative ways to succeed and conditions shared by different branches. Test the rule in both directions:
could it accept work that misses the objective, or reject work that meets it? Only then combine the component estimates.

For example, suppose the learner defines success as “compute the correct balance and deliver a copy either on paper or electronically.”
Let A mean the balance is correct, B that the paper copy arrives, and C that the electronic copy arrives. The rule is **A AND (B OR C)**.
A wrong balance fails even if both copies arrive. A correct balance succeeds if either copy arrives. It fails if neither arrives.

Samuel’s working model assumes mutual independence of the underlying component requirements. Write qA, qB and qC for their respective
failure probabilities. The objective fails in two disjoint cases: A fails, or A succeeds and both delivery methods fail. Therefore

`Ptoterr = qA + (1 − qA) × qB × qC.`

With illustrative values of 0.10 for each component, the result is 0.109, or **10.9%**. If the learner requires **both** copies, the rule
becomes A AND B AND C. With the same inputs the result is now `1 − 0.90³ = 27.1%`. The 10% inputs are assumptions for the example.
The calculation illustrates how the learner’s choice of objective affects the result.

Independence also needs scrutiny. If both copies go to the wrong recipient because both used one bad address record, their failures can
be related. Then use the joint probability of both delivery failures given a correct balance, if that information is available. If the
inputs cannot support a total, state what is missing. Bayes’ theorem can update a component estimate when a prior and likelihoods are
available. The success rule determines how the component probabilities combine into the probability of missing the objective.
In a repeated review, record the new evidence or correction behind any change in the numbers. Stable numbers alone establish only that
the estimate has stopped changing.

[ledger]: https://learn.microsoft.com/en-us/dynamics365/business-central/payables-how-apply-purchase-transactions-manually

### How I would teach it

Give a new user a copy of the three invoices, let them choose the question, and let them stop after reading the draft. The manager’s job
is to provide time, examples, and a way to check the result. The learner’s job is to decide whether the answer is good enough for the
intended use. A concrete sign of progress is that the learner can point to one BQA row, explain why it matters, and name the record that
would settle it.

If the learner and agent disagree, save the original prompt and answer. In the next version, change the disputed instruction or add
the missing record. Compare the affected row and the revised answer side by side. This is the practical DTA/DTE connection I see in
Samuel’s proposal: the reader can follow a decision from an instruction, through an assumption, to the evidence that would change the
result. Whether this practice reduces errors across projects remains a question for experience to answer.

[Codex’s BQA of this revision](BQA_ARTICLE_REVIEW_20261129_0317_MST.md)

## Original text supplied

The block below is reproduced as supplied, including its wording, spelling, punctuation, and line breaks.

```text
How to train on agentic AI
Samuel Gray III
You

20261128 1515MDT

How to overcome an innate fear of digital technology and bond constructively with an agentic AI agent that you trust.

Everyone has a range of fears from primeval to cerebral. Just as they will demonstrate a fear of agentic AI from First Contact to Acceptance
and Trust. If the neophyte is forcibly introduced to something in a way which minimized their control of the introduction and maximises
their consequence from the introduction, then they are likely to respond to the experience in a negative way, building on their previous
suspicions of earlier forced and negative interactions.

This the wise technophobe learns to learn and adapt to new technology in a conservative, gentle, low-risk "reward over risk" manner.

The wise "engineering manager" does not bind the hands and feet and tape the mouths of their employees and throw them over the safety-rail
into the agentic AI pool.

The necessary intermediate steps to be taken are the decision of the software-developers who know that their management wants them to adopt,
and hopefully adapt, to agentic AI technology.

But said management should develop a training-program to ease and accelerate that adoption.

Now I have to ask those who continue to fear agentic AI. How much engineering-managrment experience did you have when you decided to promote
your software-development experience as a suitable background for agentic AI use?

In my opinion...whatever it is worth to you...QA for agentic AI-based development.and production should start and end with the following
prompt:

"Are you sure that you have not made any logical or factual errors in your work so far? If not, just in case, make 'basic QA' start with one
table question.

Start the QA table by listing the type of potential error for which you suspect that the probability of your error is nonzero. Add a new
line for each unverified assumption and/or ogical inference. List the associated estimated error probability to the right of each line in a
third column labeled "Perr". To the right of that column, for each Perr, indicate the possible sources of error that contribute to Perr in a
Bayesian manner.

Finally for the table label, calculate Ptoterr using Bayes Theorem and display Ptoterr in the table label along with the project name,
project prompt-input+output response zip-file name and timestamp with the timestamp to the nearest second in local time".

Keep repeating that basic QA prompt using the set of previous responses as input to thr next basic QA iteration, until Ptoterr settles to a
long-term value.

This will allow the user to identify and examine their own 'hallucinatations' independently of agentic AI before they accuse the agentic AI
of AIH and AI Translation Error.

#BasicCommnicationTheory

#CheckYourAssumptions

#JustAskCodex

#VibecodingMafia


Sam Gray
gray3s@outlook.com
```
