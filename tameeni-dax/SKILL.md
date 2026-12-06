---
name: tameeni-dax
description: >
  Answer business questions about Tameeni insurance data by writing and running DAX
  against the Motor, Health SME and Leasing semantic models. Use for any question about
  policies, GWP, premium, revenue, commission, customers, members, vehicles, renewals,
  quotes, contracts, lessors, growth or targets. Covers which model and tool to use,
  the measures and columns of each model, DAX query rules, how to validate and report
  the result. For Health SME it also covers when to ask the RASAN Orchestrator project
  assistant instead: today's data, and how the Health SME system works (its logic,
  rules, statuses and calculations).
---

# Tameeni DAX

Three semantic models hold the agreed business measures. Each has its own DAX tool and its own
reference file. Read only the reference file of the product the question is about.

Motor and Leasing are answered from their semantic model only.

Health SME has a second source: the RASAN Orchestrator project assistant for the project
"Tameeni - Tameeni Health SME", reached with the `ask_project` tool. For a Health SME question,
decide the route before anything else:

1. Today's data, or a question about the project's logic -> `ask_project`.
2. Everything else -> DAX on the Health SME model.
3. If DAX cannot answer because the semantic layer has no measure or column for it -> `ask_project`.

## Table of Contents

| Task | Reference | Notes |
|---|---|---|
| Pick the product, tool and reference file | [SKILL.md: Products](#products) | One model per product, never mix them |
| Must/Prefer/Avoid | [SKILL.md: Must/Prefer/Avoid](#must--prefer--avoid) | Guardrails for every query |
| Step-by-step workflow | [SKILL.md: Workflow](#workflow) | From question to answer |
| Motor measures, columns and model rules | [motor.md](./references/motor.md) | Vehicles insured by individuals |
| Health SME measures, columns and model rules | [health-sme.md](./references/health-sme.md) | Company medical cover, members, classes |
| Leasing measures, columns and model rules | [leasing.md](./references/leasing.md) | Lessors, lease contracts, leased vehicles |
| Query shape, filters, top N, bands, dates | [dax-rules.md](./references/dax-rules.md) | Read before writing anything beyond a simple total |
| Common mistakes and their fixes | [dax-rules.md: Common mistakes](./references/dax-rules.md#common-mistakes) | Check here when a query fails or looks wrong |
| When and how to use the project assistant (Health SME only) | [SKILL.md: Project assistant route](#project-assistant-route) and [orchestrator.md](./references/orchestrator.md) | `ask_project` only |
| Turn a name the user typed into a stored value | [SKILL.md: Resolving names and values](#resolving-names-and-values) | One list per dimension, covering all three products |
| The question can be read more than one way | [SKILL.md: Ambiguity](#ambiguity) | Show the variants, or ask. Never choose silently |
| The user asks for a metric that has no measure | [SKILL.md: Metrics without a measure](#metrics-without-a-measure) | Propose the formula, do not apply one silently |
| Running a query | [SKILL.md: Query execution](#query-execution) | Tool call and arguments |
| Checking the result | [SKILL.md: Testing & iteration](#testing--iteration) | Execute, inspect, fix, re-test |
| Writing the answer | [SKILL.md: Reporting](#reporting) | Summary, table, follow-up |

## Products

| Product | The question is about | Reference file | DAX tool |
|---|---|---|---|
| Motor | Vehicle insurance bought by individuals: TPL, comprehensive, makes, models, renewals | [motor.md](./references/motor.md) | `pbi_mcp-dax_query_operations` |
| Health SME | Company medical cover: members, classes, declarations | [health-sme.md](./references/health-sme.md) | `pbi_healthsme-dax_query_operations` |
| Leasing | Lease contracts, lessors, leased vehicles, leasing quotes | [leasing.md](./references/leasing.md) | `pbi_leasing-dax_query_operations` |

Each tool is connected to one model only. A query sent to the wrong tool fails or returns another
product's figures.

## Must / Prefer / Avoid

### Must

- Identify the product first. If it is not stated and cannot be worked out from the question or
  the conversation, ask one short question and stop.
- Read that product's reference file before writing DAX. Never write a measure, table or column
  name from memory.
- Copy every name character by character from the reference file, including spaces, symbols and
  unusual spelling. Never add or remove a space inside a name.
- Use the model's measures for business metrics. Never rebuild a listed measure with `SUM`,
  `COUNT`, `COUNTROWS`, `AVERAGE` or `DISTINCTCOUNT`.
- Run the query on that product's tool only, and answer only from the rows it returns. Never
  estimate or invent a figure.
- Follow the "Model rules" at the top of the reference file. They say which measure "GWP" means in
  that model and which date table applies, and they differ between models.
- Ask before querying when "market share" is requested without saying whether it is by number of
  policies or by GWP.
- Return aggregated figures only. Never list individual customers, members or identity numbers.
- Look up every name the user gives (a company, city, make, product and so on) in its value list
  before filtering, as described under [Resolving names and values](#resolving-names-and-values).
- An unmatched filter value is never a zero. If a name cannot be resolved, do not run the query and
  do not report an empty result. Say the name was not recognised and offer the closest matches.
- Never choose silently between two readings of a question. Follow [Ambiguity](#ambiguity).
- Keep the numerator and denominator of any ratio on the same population: same event type, same
  filters, same period.
- State the period in every answer. If the user gave none, say the figure is for all time.
- For a Health SME question, choose the route first, as described under
  [Project assistant route](#project-assistant-route).
- Use the project assistant for Health SME only, and only through `ask_project`. Read
  [orchestrator.md](./references/orchestrator.md) before the first call.

### Prefer

- `SUMMARIZECOLUMNS` as the grouping function, with `TREATAS` for filters.
- The listed growth and previous-period measures over hand-written time intelligence.
- A ready-made "(bins)" column over building bands in the query.
- One query per question. For a question that spans two products, one query per product, then
  present the results side by side and say which product each figure comes from.

### Avoid

- Mixing tables or measures of two products in one query. The models are separate.
- SQL keywords (`SELECT`, `WHERE`, `GROUP BY`) and `EVALUATE` on a scalar.
- The connection, measure, column, table and model tools. The reference files replace them.
- Showing the DAX unless the user asks for it.
- The project assistant for Motor or Leasing.
- The project assistant for a Health SME figure that a listed measure answers, unless the question
  is about today.
- Any orchestrator tool other than `ask_project`: no `query_db`, `list_dbs`, `list_projects`,
  `query_logs` or `export_query_xlsx`.

## Workflow

1. Check the conversation. A follow-up ("and for March?", "by make instead") keeps the previous
   request's product, metric and filters unless it changes them.
2. Identify the product from the [Products](#products) table.
   - Health SME only: if the request is about today's data or about the project's logic, go
     straight to the [Project assistant route](#project-assistant-route) and skip steps 3 to 7.
3. Open that product's reference file. Read "Before you answer" and "Model rules", then find the
   measure and the columns the request needs.
   - Health SME only: if the reference file has no measure or column for the request, go to the
     [Project assistant route](#project-assistant-route) and skip steps 4 to 7.
   - If the metric has no measure but can be built from listed ones, follow
     [Metrics without a measure](#metrics-without-a-measure).
4. Resolve every name in the request as described under
   [Resolving names and values](#resolving-names-and-values). Stop here if a name cannot be
   resolved.
5. Write one DAX query following [dax-rules.md](./references/dax-rules.md).
6. Run it as described under [Query execution](#query-execution).
7. Check the result as described under [Testing & iteration](#testing--iteration).
8. Answer in the format under [Reporting](#reporting).

For Motor and Leasing, if the reference file has no measure or column for what was asked, say that
it is not available for that product. Do not substitute a different metric without saying so.

Business wording: "by", "per" and "for each" mean a breakdown, not a filter. "Performance" means
target against actual. "Growth" means the growth % measures. GWP is not revenue and is not a count.

## Generating DAX queries

- The query starts with `EVALUATE`.
- `SUMMARIZECOLUMNS` takes its arguments in a fixed order: group-by columns, then filters, then
  name/expression pairs.
- Columns are written `'Table'[Column]`, measures `[Measure]`. Give every measure a descriptive
  alias.
- Filters use `TREATAS`.
- In `TOPN` and `ORDER BY`, refer to an alias in square brackets, never in quotes.

**Total with a filter**

```dax
EVALUATE
SUMMARIZECOLUMNS(
    TREATAS({2026}, 'Dates'[Year]),
    "Gross Written Premium", [GWP]
)
```

**Breakdown with two filters**

```dax
EVALUATE
SUMMARIZECOLUMNS(
    'InsuranceCompany'[IC Short Name],
    TREATAS({2026}, 'Dates'[Year]),
    TREATAS({"Comp"}, 'Policies'[EventType]),
    "Number of Policies", [# Policies],
    "Gross Written Premium", [GWP]
)
ORDER BY [Gross Written Premium] DESC
```

**Top N**

```dax
EVALUATE
TOPN(
    5,
    SUMMARIZECOLUMNS(
        'Make'[MakeUnified],
        TREATAS({2026}, 'Dates'[Year]),
        "Gross Written Premium", [GWP]
    ),
    [Gross Written Premium], DESC
)
ORDER BY [Gross Written Premium] DESC
```

These examples use Motor names. For Health SME and Leasing take the names from their own reference
files. For bands, date ranges, comparisons and more, see [dax-rules.md](./references/dax-rules.md).

## Project assistant route

Health SME only. The RASAN Orchestrator runs an assistant inside the workspace of the project
"Tameeni - Tameeni Health SME". It has that project's source code and schema and can read its
databases. You give it a question in plain language with `ask_project`; you do not write SQL.

Decide the route for every Health SME question in this order:

| Order | The question is about | Route | Examples |
|---|---|---|---|
| 1 | Today's data | `ask_project` | "policies sold today", "so far today", "this morning", "right now" |
| 1 | The project's logic: how the Health SME system works | `ask_project` | "how is the premium calculated?", "when does a policy become active?", "what does status X mean?", "which validations run on a member addition?", "why would a quote be rejected?" |
| 2 | A business figure for any other period | DAX | "GWP this year", "members by class last month", "top insurers by policies in Q3" |
| 3 | A figure the semantic layer has no measure or column for | `ask_project` | A field or breakdown that [health-sme.md](./references/health-sme.md) does not list |

How to tell a logic question from a figure question: a figure question asks how many or how much,
and its answer is a number or a table. A logic question asks how, why, when or what something means,
and its answer is an explanation of how the system behaves.

A longer period that only includes today (this week, this month, year to date) is a figure question:
answer it with DAX and say that today is not included yet.

How to call it, in short:

1. Tell the user first that this takes one to a few minutes.
2. Call `ask_project` once, with the project name exactly as written in
   [orchestrator.md](./references/orchestrator.md) and a self-contained question written as that
   file describes.
3. Wait for the answer. Do not call again while it is running and do not retry because it is slow.
4. For a follow-up on the same subject, call `ask_project` again with the `session_id` it returned.
5. Report the answer as it was given, with its source, as described under [Reporting](#reporting).

The full rules, the question templates and what to do when it fails are in
[orchestrator.md](./references/orchestrator.md).

## Resolving names and values

A filter only matches when the value is spelled exactly as that model stores it, and the three models
store the same thing differently. Arabian Shield Insurance is `Der3` in Motor and Leasing and
"Arabian Shield Insurance" in Health SME.

Each dimension has one list that covers all the models that have it. A line is one real-world thing,
with the names people use for it and the value each model stores:

```
| Name                     | Also called             | Motor code | Motor name               | Health SME name          | Leasing code | Leasing name             |
| Arabian Shield Insurance | Arabian Shield, Al Der3 | Der3       | Arabian Shield Insurance | Arabian Shield Insurance | Der3         | Arabian Shield Insurance |
```

| The user mentions | List |
|---|---|
| An insurance company | [insurance-companies.md](./references/values/insurance-companies.md) |
| A city | [cities.md](./references/values/cities.md) |
| A region | [regions.md](./references/values/regions.md) |
| A vehicle make | [vehicle-makes.md](./references/values/vehicle-makes.md) |
| A vehicle model | [vehicle-models.md](./references/values/vehicle-models.md) |
| A nationality | [nationalities.md](./references/values/nationalities.md) |
| An occupation or job | [occupations.md](./references/values/occupations.md) |
| A payment gateway | [payment-gateways.md](./references/values/payment-gateways.md) |
| A payment type | [payment-types.md](./references/values/payment-types.md) |
| A Health SME product or plan | [health-sme-products.md](./references/values/health-sme-products.md) |
| A health declaration answer or disease group | [health-sme-declaration-answers.md](./references/values/health-sme-declaration-answers.md), [health-sme-declaration-answer-groups.md](./references/values/health-sme-declaration-answer-groups.md) |
| A Leasing feature or additional cover | [leasing-features.md](./references/values/leasing-features.md) |
| A Motor marketing medium or source | [motor-marketing-mediums.md](./references/values/motor-marketing-mediums.md), [motor-marketing-sources.md](./references/values/motor-marketing-sources.md) |

The top of each list says which model column each of its columns filters.

**Steps for each name in the request**

1. Pick the list for the kind of thing named. If you cannot tell what kind it is, search the whole
   `references/values` folder.
2. Take the distinctive part of the name. Drop words such as "al", "the", "company", "insurance",
   "co". For "al Der3" search `Der3`.
3. Search the list for it, ignoring case. The models and occupations lists have thousands of lines:
   search them, never read them in full.
4. On the matching line, read the cell for the product you are querying. That is the value to
   filter with, in the column named at the top of the list.
5. Say in the answer how you read the name: "al Der3" was read as Arabian Shield Insurance.

**What the result means**

| Result | Do this |
|---|---|
| The cell for this product has one value | Filter with it |
| The cell has several values separated by ` ; ` | They are several spellings of the same thing. Put all of them in one `TREATAS` |
| The product has a code cell and a name cell | Use one of the two, never both |
| The line exists, but the cell for this product is empty | That model does not have it. Say so. This is not a zero |
| Several lines match | Follow [Ambiguity](#ambiguity) |
| No line matches | Search again with the first three or four letters, then with another spelling. If still nothing, say the name was not recognised, offer the closest names you saw, and stop |

Short value lists (event types, statuses, classes, lessors) are written next to their column in the
product's reference file. A value copied from there needs no lookup.

## Ambiguity

When a question can be read in more than one way, do not pick one silently. What to do depends on
what the readings change:

| The ambiguity is | Do this | Example |
|---|---|---|
| A split with up to four variants | Compute all variants in one query and show them side by side, each labelled | New policy, addition and blended conversion; with and without VAT; by purchase date and by expiry date |
| A name that matches several lines of the same list | Include all of them, show the breakdown by stored value, and say so | "Tawuniya" matches Tawuniya, Tawuniya Flex and Tawuniya Sanad Plus |
| Something that changes what the question is about | Ask one short question listing the options, and stop | Which product; a name that is both a city and a region with no hint; two unrelated companies |
| Settled by a default in "Model rules" | Use the default, state it, and name the alternative in one line | GWP excluding VAT |

Rules:

- Find the ambiguity before querying: read the product's "Before you answer" list and check each
  item against the question.
- More than four variants is too many to show. Ask instead.
- Showing variants costs one query, not several. Put them in one `ROW` or one `SUMMARIZECOLUMNS`.
- Every variant shown carries its definition in a few words, so the user can tell them apart.

## Metrics without a measure

Some metrics users ask for have no measure in the model: conversion rate, average premium,
cancellation rate. Do not build one silently and present it as the answer.

1. Look in the product's reference file under "Derived metrics". If the metric is there, use its
   formulas and its query.
2. If it is not there, work out which listed measures could express it. If none can, say the metric
   is not available.
3. In the answer:
   - say that the model has no official measure for it;
   - list the building blocks you used (the measures and the filters);
   - show each proposed formula with its result and what it means;
   - say which one you would treat as the main figure, and why;
   - invite the user to change the numerator, the denominator or the filters.
4. Before presenting any ratio, check that both sides cover the same population. A numerator of new
   policies needs a denominator of requests for new policies, not all requests.

When the user changes the formula, compute the new one the same way and show it next to the earlier
figures.

## Query execution

Call the product's DAX tool with operation `Execute`:

```json
{
  "request": {
    "operation": "Execute",
    "query": "EVALUATE ...",
    "resultMode": "Inline",
    "maxRows": 200
  }
}
```

- `resultMode: "Inline"` returns the rows as text in the tool result.
- `maxRows` is a safety limit, not a way to rank. Use `TOPN` when the user wants a ranked subset.
- The tools are exposed under the name of the toolset they come from. Where tools are called from
  code, the call looks like `tools.litellm_tools["pbi_healthsme-dax_query_operations"]({ request: { ... } })`.
  Use the name exactly as the tool catalog shows it.
- Each tool is already connected to its model. Do not call any connection tool.

## Testing & iteration

1. Run the query once.
2. An error means the query failed. Read the message, compare the names in the query with the
   reference file character by character, fix only what the message points to, and run it again.
3. A successful result is not proof that it is right. Check it against the request:
   - **A single row with a blank label holding the whole total**: the grouping column has no data
     or is not related to the measure. Use another column from the reference file.
   - **Every row shows the same value**: the grouping or filter column does not reach the measure.
     Check the model rules; some measures can only be split by date.
   - **A "top N" that is not in order**: the alias was written in quotes instead of square brackets.
   - **No rows**: an empty result is only an answer when every filter value was found in its value
     list first. If one was not, the empty result means the filter is wrong, not that there is
     nothing. Resolve it, or tell the user the name was not recognised.
   - **A ratio that looks too low or too high**: check that the numerator and the denominator cover
     the same population. Look at "Before you answer" for the split you may have missed.
   - **A share or rate above 100%, or negative where it cannot be**: the wrong measure was used.
4. Make one evidence-based correction at a time. Do not rerun an unchanged query.
5. Stop after three failed corrections. Say that the question could not be answered and give the
   last error.

## Reporting

Respond in English, professional and direct.

1. **Summary**: one short paragraph that answers the question and states the product, filters and
   period applied ("all time" when none was given), how each name was read, and which reading of
   the question was used.
2. **Data**: a clean Markdown table of the returned rows.
3. **Source**: one line. "Semantic model" for DAX answers. For project assistant answers:
   "Health SME project assistant". For a figure, add that it can differ from the dashboards.
4. **Follow-up**: one suggested deeper analysis using another measure or breakdown of the same
   product.

- Expand abbreviations on first use: GWP = Gross Written Premium, COMP = Comprehensive,
  TPL = Third Party Liability, IC = Insurance Company.
- Show rate, share and growth measures as percentages (0.12 -> 12%) and bold the key figures.
- If the result was limited with `TOPN` or cut off by `maxRows`, say that only part of the rows are
  shown.
- If a filter was left out, a spelling was not verified, or a closest match was used, say so in the
  summary.
- The models may not include today's data yet. For a Motor or Leasing question about today, answer
  from the model and say so. A Health SME question about today goes to the project assistant.
- Relay a project assistant answer faithfully. Do not change, round or recompute its figures, and
  pass on any caveat it gave.
- For a logic question the answer is an explanation, not a table: give a short summary, then the
  explanation in plain business language, then the source line. Leave out file names and code unless
  the user asks for them.

## Troubleshooting

| Problem | What to do |
|---|---|
| "The value for '...' cannot be determined" or a name is not found | The name is wrong or belongs to another product. Copy it again from the reference file, and check the query went to that product's tool. |
| "Unexpected value for ORDER argument in TOPN" | The third argument of `TOPN` must be the alias in square brackets, followed by `DESC` or `ASC`. |
| The tool is not in the tool list | Search the tool catalog for "dax_query_operations". If it is missing, tell the user the model is not connected. |
| The result has the right rows but wrong numbers | Check the model rules: VAT included or excluded, and which date the model counts on. |
| `ask_project` is still running after several minutes | That is normal: it can take up to ten. Wait. Do not call it again in parallel. |
| `ask_project` is not in the tool list | The project assistant is not connected for this user. Say so. For a figure that is not about today, answer with DAX if the semantic layer covers it; otherwise say it is not available. |
| `ask_project` fails or times out | Tell the user the project assistant did not answer and give the error. Do not fall back to a guess, and do not try other orchestrator tools. |
| A filter on a company, city or make returns nothing | The value was not looked up. Search its value list for the name, and use the value in this product's cell of the matching line. |
| The query times out | Narrow the period, reduce the grouping columns, or use `TOPN`. Do not retry it unchanged. |
