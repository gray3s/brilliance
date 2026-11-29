Author: Samuel A. Gray III, All rights reserved | Timestamp: 2026-11-29 04:20 MST

# Basic QA method — Revision 1

**Method revision:** Rev. 1 **Document revision:** Rev. 1 **Intended use:** Introduce vibecoders to agentic AI through controlled,
inspectable practice and a visible method for checking agent work.

## Purpose

Basic QA (BQA) is a structured review of an agentic AI response produced from a project prompt-set. It checks the factual and logical
quality of the result and, when disclosed, the procedure the agent used to produce it. The prompt-set, available agent analysis, supporting
material, and returned response form the review record.

BQA aims to make a repeatable, evidence-based assessment of a specific agent response, even when the response process is nondeterministic.
It identifies which claims are supported, which inferences follow, which errors can be established, and what remains unresolved. It does
not treat an agent's assertion as evidence that the assertion is true. The current method reports facts-and-logic findings and does not
calculate `Ptoterr`.

The purpose of BQA is to give people entering agentic AI use a practical, low-risk way to inspect an agent's work, understand how it reached
a result when its procedure is available, and decide whether the result is fit for the intended use. This supports user control, learning,
and constructive trust through experience rather than requiring acceptance of an unchecked answer.

## Scope

Review one specific project output at a time. Identify the exact prompt-set and response being checked. If the agent's intermediate analysis
or source materials are available, include them. If they are unavailable, record that limitation and inspect the path from the prompt to the
response using the evidence that is available.

The target is the response produced by processing the prompt-set. BQA checks the final result against the prompt. It also checks the agent's
procedure when that procedure or analysis is included in the available response record. BQA can examine only the prompt, result, procedure,
evidence, and other materials made available to it. If the procedure is absent, report that it could not be reviewed. Do not infer that the
procedure was valid merely because the final result is correct.

## Procedure

### 1. Fix the instance under review

Record the project name, prompt-set, exact output response, version or filename, local timestamp, and any prompt/input-plus-output archive.
If no archive was supplied, record **Not supplied**. Do not silently substitute a different response or later project version.

### 2. Identify the result and disclosed procedure

Read the response and identify the final result and each disclosed procedural step, factual claim, assumption, inference, calculation, and
conclusion. Relate each item to the prompt requirement it addresses. Derive checkable claims from the prompt and response, then conduct the
checks independently. Keep result review separate from procedure review.

### 3. Check factual claims

For each factual claim, identify the source needed to establish it. Check project records, supplied evidence, or authoritative sources as
appropriate. Record whether the claim is verified, contradicted, or unresolved. Distinguish what a record directly shows from what the
response infers from it. If a reference is absent, incomplete, inaccessible, or does not support the claim, state what is missing.

### 4. Check logic

For each inference, state its premises and conclusion. Check whether the premises support the conclusion. Try a counterexample, an
alternative explanation, or a case where the premises hold but the conclusion fails. Record missing premises or conditions. Mark the
inference valid, invalid, or unresolved, and explain the reason.

For calculations, reproduce the computation and check the units, definitions, and requested output form. Check that the response answers the
prompt as written and that the prompt's requirements were interpreted consistently.

### 5. Report findings

Report findings for the result and disclosed procedure separately. For each, report factual support and logical validity as valid, invalid,
or unresolved. A correct result does not establish that the procedure was correct. An invalid procedure may produce the correct answer by
coincidence. If only the result is provided, assess the result and mark procedure review unavailable. Identify each confirmed factual or
logical error and correct it when the evidence permits. Keep unresolved points distinct from confirmed errors.

Use a table with these columns:

| Column | What to record |
|---|---|
| Error type | Factual error or logical error |
| Claim or inference | Exact response statement or reasoning step under review |
| Evidence or premises | Records, sources, or stated premises relevant to the check |
| Check and result | Verification, contradiction, counterexample, correction, or missing evidence |
| Status | Valid, invalid, or unresolved, as applicable |

The current BQA method sets aside numerical `Ptoterr`. Do not assign probabilities or calculate `Ptoterr` unless Samuel later restores that
part of the method. Report factual support and logical validity directly. A correct result does not prove the procedure was valid. An
incorrect procedure may produce a correct result by coincidence. If the procedure is unavailable, mark it unavailable rather than inferring
that it was valid.

## Revision history

Save each BQA analysis of the same project output as a separate, timestamped revision. Label the first analysis **BQA Revision 1**. Label
each subsequent analysis of that same output as the next revision and identify the prior BQA result it checks. Keep separate revision chains
for distinct project outputs. If the project response changes materially, identify the new response version and start a separate chain
unless Samuel directs otherwise.

Preserve the prompt-set, response, table, evidence, corrections, and unresolved issues in each revision. Never overwrite an earlier result.
If a BQA result itself is reviewed, make that result the new response under review and state its factual and logical claims. Recursion
can expose and correct an earlier BQA error when the later pass independently checks the claims, premises, and evidence. It does not
guarantee correction. A later pass may repeat the same mistaken assumption, introduce a new error, or lack evidence needed to resolve the
issue. Record each pass separately, identify corrections and their basis, and mark unresolved issues rather than claiming repetition
alone proves the result. This keeps each iteration auditable and allows a later review to identify errors in an earlier review.

## Examples of BQA implementation

These examples increase in prompt-set complexity. Each BQA checks the result and reviews the procedure only when the agent supplies it.

### Example 1 — Add two integers

**Prompt:** Add the integer values 1 and 2. Return the answer. **Response:** `3`.

| Review target | Type | Check | Finding |
|---|---|---|---|
| Result | Logical/arithmetic | Recompute `1 + 2`. | `3` is correct. |
| Procedure | Unavailable | No steps were included. | Cannot determine how the agent reached `3`. |

The result is correct. The procedure is unavailable. BQA does not infer a valid method from a correct answer.

### Example 2 — Apply invoice payments and credits

**Prompt-set:** Invoice A is $100, Invoice B is $80, and Invoice C is $20. A $40 payment is applied to A. A $10 credit is applied to B.
Report the total remaining balance and show the calculation. **Response:** A has $60 due, B has $70 due, and C has $20 due, for a total of
$150. The calculation is `($100−$40)+($80−$10)+$20`.

| Review target | Type | Check | Finding |
|---|---|---|---|
| Facts | Factual | Compare the amounts and allocations with the supplied prompt-set. | The response uses each supplied amount and allocation correctly. |
| Result | Arithmetic | Recompute `60+70+20`. | The total is $150. |
| Procedure | Logical/arithmetic | Check that each payment or credit is applied to the designated invoice before summing. | The disclosed steps follow the supplied allocation rules. |

The result and disclosed procedure are valid for the supplied records. If the response omitted the calculation, BQA could still check the
total but would mark the procedure unavailable.

### Example 3 — Reconcile a filtered, converted report

**Prompt-set:** Prepare a report of open invoices as of March 31. Include only invoices with status `OPEN`, exclude `VOID`, apply posted
payments and credits through March 31, and convert each remaining CAD balance to USD at the supplied rate of 0.74 USD per CAD. Use the
records below and show the filtering and calculation steps.

| Record | Amount | Currency | Status | Posted adjustment through March 31 |
|---|---:|---|---|---:|
| I-1 | 100 | CAD | OPEN | Payment 20 CAD |
| I-2 | 50 | CAD | VOID | None |
| I-3 | 40 | USD | OPEN | Credit 5 USD |

**Response:** Include I-1 and I-3, exclude I-2. I-1 has 80 CAD open, converted at 0.74 to 59.20 USD. I-3 has 35 USD open. The total open
balance is 94.20 USD.

| Review target | Type | Check | Finding |
|---|---|---|---|
| Factual inputs | Factual | Compare status, amount, adjustments, cutoff date, and rate with the supplied records. | Values match the prompt-set. |
| Filtering | Logical | Include `OPEN` records and exclude `VOID` records. | I-1 and I-3 are included, and I-2 is excluded. |
| Adjustments | Logical/arithmetic | Subtract posted adjustments from included invoice balances. | I-1 is 80 CAD, and I-3 is 35 USD. |
| Conversion | Arithmetic | Multiply 80 CAD by 0.74 USD/CAD. | I-1 converts to 59.20 USD. |
| Total | Arithmetic | Add 59.20 USD and 35 USD. | Total is 94.20 USD. |
| Procedure | Logical | Trace the disclosed filtering, adjustment, conversion, and summation steps. | Steps match the prompt and support the result. |

The facts are supported by the supplied prompt-set, and the disclosed logic and arithmetic are valid. If the agent had returned only
`$94.20`, BQA could verify that result from the records but could not inspect the hidden procedure. If a procedure used an invalid rule but
happened to produce $94.20, result validity and procedure validity would receive different findings.

**General finding format:** State which facts are verified, contradicted, or unresolved. Separately state which reasoning steps are valid,
invalid, or unresolved. Identify the specific error and its effect on the result. Keep the prompt-set, response, disclosed procedure, and
evidence attached to the saved BQA revision. No `Ptoterr` is calculated under this method.

## Building user trust through progressive tasks

BQA can support a user's developing trust in an agent when the user begins with simple prompt-sets and advances to more complex tasks
only as the results and disclosed procedures remain understandable and reliable. The user reviews each response, checks the available
reasoning, and records errors or unresolved claims. As prompt-sets add more facts, dependencies, and steps of analysis, the user can
observe whether the agent continues to reason correctly.

The user may stop increasing task complexity when an error or pattern of errors reduces confidence in the agent's reasoning. The user
can then revise the prompt-set, adjust the agent or its instructions, or try a different agent, and inspect the resulting response
through another round of BQA. Repeated BQA runs can reveal recurring strengths and weaknesses, though runs by the same agent may repeat
the same failure mode. The record helps the user decide which tasks the agent can support and where closer review is needed. Trust
remains the user's judgment based on observed performance, not a guarantee produced by BQA.

### Distinguishing logical and arithmetic errors

Logical errors concern whether a conclusion follows from its premises. Arithmetic errors concern whether a numerical operation was
calculated correctly. They can occur separately or together.

For example, `1+1=2` does not imply `1*1=2`. The statement that the first equation does not establish the second is logically correct.
The equation `1*1=2` is arithmetically incorrect. If an agent presents the first equation as its reason for asserting the second, the
response contains both a logical error in the inference and an arithmetic error in the resulting equation. If it merely says the first
equation does not imply the second, its logic is valid and no incorrect multiplication result has been asserted.
