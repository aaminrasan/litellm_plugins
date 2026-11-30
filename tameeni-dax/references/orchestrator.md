# RASAN Orchestrator project assistant

How to use the `ask_project` tool for Health SME: today's data, questions about how the Health SME
system works, and figures the semantic model cannot answer.

## Contents

- [Project](#project)
- [What ask_project does](#what-ask_project-does)
- [When to use it](#when-to-use-it)
- [Writing the question](#writing-the-question)
- [Question templates](#question-templates)
- [Sessions and follow-ups](#sessions-and-follow-ups)
- [Waiting and failures](#waiting-and-failures)
- [Using the answer](#using-the-answer)
- [What not to do](#what-not-to-do)

## Project

Pass this as `project`, exactly as written:

```
Tameeni - Tameeni Health SME
```

There is no tool for looking projects up, so never use another name. If the tool reports that the
project does not exist or cannot be opened, tell the user and stop.

## What ask_project does

`ask_project` sends one question to an assistant that runs read-only inside the project's workspace.
That assistant has the project's source code and schema, and it can query the project's databases
with the permissions of the person whose API key is in use.

| Argument | Meaning |
|---|---|
| `project` | The project name above |
| `question` | The full question in plain language |
| `session_id` | Optional. Continues an earlier conversation with the assistant |

It returns the answer together with a `session_id`. It blocks until the answer is ready, typically
one to a few minutes, and fails after ten.

The assistant never changes the project: no edits, no commits, no writes to a database.

## When to use it

Health SME only. Check in this order:

1. **Today's data.** Any figure for today: "today", "so far today", "this morning", "right now".
2. **The project's logic.** How the Health SME system works: how something is calculated, what a
   status or field means, which rules and validations apply, what happens in a flow, why a case ends
   up in a given state. The assistant has the source code, so it can answer from how the system is
   actually built.
3. **A figure DAX cannot answer.** Only after opening [health-sme.md](./health-sme.md) and finding no
   measure or column for it.

Every other Health SME figure goes to DAX. A figure for a period that only includes today (this
month, year to date) is a DAX question.

It is slow and it runs a second assistant, so do not use it for a figure DAX can give.

## Writing the question

The project assistant does not see this conversation. It only gets the text of `question`. Write it
so that someone with no context could answer it:

For a figure:

- **State the metric in words, with its definition.** "Number of purchased policies" is clearer than
  "sales". If the user means the same thing a dashboard measure means, say so: "counted the way
  purchased policies are counted, excluding cancelled quotes".
- **Give explicit dates.** Write "on 2026-11-29" or "from 2026-11-01 to 2026-11-29", never "today"
  or "this month". Work the dates out from today's date first.
- **Name every filter and breakdown.** Product, insurance company, class, city, whatever applies.
- **Say what shape you want back.** A single number, or a table with named columns, sorted how, and
  how many rows at most.
- **Ask for aggregated figures.** Add that no identity numbers, phone numbers, emails or names are
  to be returned.
- **Ask how it was calculated.** Request the tables and conditions used and the time of the latest
  record, so the answer can be explained and checked.
- **One question per call.** Do not bundle unrelated questions.

For a logic question:

- **Name the subject precisely.** The feature, flow, status or calculation the user means, in the
  user's own words, plus any term from the conversation that pins it down.
- **Say what kind of answer you need.** The rule or steps in plain business language, the conditions
  that apply, and any exceptions.
- **Ask for the explanation to come from the code as it is now**, and for it to say so when
  something is unclear or handled in more than one place.
- **Ask for no code listings** unless the user wants them.

Do not put SQL in the question. The assistant knows the schema; describe the result you need.

## Question templates

**A figure**

```
For the Health SME product, I need <metric, defined in words>.

Period: <explicit start date> to <explicit end date> (inclusive), by <which date: purchase /
payment completed / created>.
Filters: <filter 1>; <filter 2>. If none, say "no other filters".
Breakdown: <columns to group by>, or "a single total".
Output: a table with columns <column names>, sorted by <column> descending, at most <N> rows.

Return aggregated figures only. Do not include identity numbers, phone numbers, emails or names.
State which tables and conditions you used, and the timestamp of the most recent record included.
```

Example:

```
For the Health SME product, I need the number of purchased policies and the total premium
excluding VAT.

Period: 2026-11-29 to 2026-11-29 (inclusive), by payment completed date.
Filters: no other filters.
Breakdown: by insurance company.
Output: a table with columns Insurance Company, Policies, Premium excl. VAT, sorted by Policies
descending, at most 30 rows.

Return aggregated figures only. Do not include identity numbers, phone numbers, emails or names.
State which tables and conditions you used, and the timestamp of the most recent record included.
```

**A logic question**

```
In the Health SME system, <what the user wants to understand, in plain words>.

Explain it in business language: the rule or the steps, the conditions that apply, and any
exceptions. Base the answer on how the code works now. If the logic differs between cases, list the
cases. If something is unclear or handled in more than one place, say so.

Do not include code listings. Do not include identity numbers, phone numbers, emails or names.
```

Example:

```
In the Health SME system, how is the premium for a member addition to an existing policy
calculated?

Explain it in business language: the rule or the steps, the conditions that apply, and any
exceptions. Base the answer on how the code works now. If the logic differs between cases, list the
cases. If something is unclear or handled in more than one place, say so.

Do not include code listings. Do not include identity numbers, phone numbers, emails or names.
```

## Sessions and follow-ups

- Keep the `session_id` from the answer.
- For a follow-up on the same subject ("and by class?", "the same for yesterday"), call
  `ask_project` again with that `session_id`. The assistant keeps its context, so the follow-up can
  be short and it answers faster.
- For a new subject, start without a `session_id`.
- Do not reuse a `session_id` after an error or a timeout. Start a new one.

## Waiting and failures

- If no tool named `ask_project` is available, the project assistant is not connected for this user.
  Say so and do not look for another tool to replace it.
- Tell the user before calling that the answer takes one to a few minutes.
- Make one call and wait. Never start a second call while one is running.
- Slow is not failed. Do not retry until the tool has returned.
- If it returns an error or times out, retry once at most, with a narrower question (a shorter
  period or fewer breakdowns). If that fails too, tell the user and give the error.
- If the answer says access was refused, tell the user their orchestrator account needs database
  access for that project. Do not try another project.

## Using the answer

- Present the figures as the assistant gave them. Do not round, total or recompute them yourself
  unless the user asks, and say so when you do.
- Pass on the tables, conditions and timestamp it reported, in one line.
- Label the source: "Health SME project assistant". For a figure, add that it can differ from the
  dashboards, because it is calculated outside the semantic model.
- For a logic answer, rewrite nothing that changes the meaning. Summarise in plain business language
  and keep the conditions and exceptions it gave. Leave out file names and code unless the user asks.
- If the answer does not match the question (wrong period, wrong product, missing breakdown), ask
  once in the same session for the correction. Do not present a mismatched answer.
- If the answer contains personal identifiers despite the request, leave them out of the reply.

## What not to do

- Do not use it for Motor or Leasing.
- Do not use it for a figure DAX can answer.
- Do not use any other orchestrator tool: `query_db`, `list_dbs`, `list_projects`, `query_logs`,
  `list_log_streams`, `export_query_xlsx`, `rate_answer`.
- Do not ask it about deployments, infrastructure, credentials or logs. This skill uses it for
  today's figures, figures the model lacks, and how the Health SME system works.
- Do not ask it to change anything. It is read-only, and this skill never requests edits.
- Do not paste earlier query results or other products' figures into the question.
