---
name: tameeni-dax
description: >
  Answer business questions about Tameeni insurance data by writing and running DAX
  against the Motor, Health SME and Leasing semantic models. Use for any question about
  policies, GWP, premium, revenue, commission, customers, members, vehicles, renewals,
  quotes, contracts, lessors, growth or targets. Covers which model and tool to use,
  the measures and columns of each model, DAX query rules, and how to validate and
  report the result.
---

# Tameeni DAX

Three semantic models hold the agreed business measures. Each has its own DAX tool and its own
reference file. Read only the reference file of the product the question is about.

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
| Exact spelling of Motor filter values | [SKILL.md: Filter values](#filter-values) | Makes, models, cities, regions, insurance companies |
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

## Workflow

1. Check the conversation. A follow-up ("and for March?", "by make instead") keeps the previous
   request's product, metric and filters unless it changes them.
2. Identify the product from the [Products](#products) table.
3. Open that product's reference file. Read "Model rules", then find the measure and the columns
   the request needs.
4. If the request names a Motor make, model, city, region or insurance company, get its exact
   spelling as described under [Filter values](#filter-values).
5. Write one DAX query following [dax-rules.md](./references/dax-rules.md).
6. Run it as described under [Query execution](#query-execution).
7. Check the result as described under [Testing & iteration](#testing--iteration).
8. Answer in the format under [Reporting](#reporting).

If the reference file has no measure or column for what was asked, say that it is not available for
that product. Do not substitute a different metric without saying so.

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
    TREATAS({"COMP"}, 'Policies'[EventType]),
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

## Filter values

A filter only matches when the value is spelled exactly as it is stored. For Motor, the stored
values are listed one per line in these files:

| The user mentions | Column | Value file |
|---|---|---|
| A vehicle make | `'Make'[MakeUnified]` | [motor-makes.txt](./references/values/motor-makes.txt) |
| A vehicle model | `'Model'[Unified Model]` | [motor-models.txt](./references/values/motor-models.txt) |
| A city | `'City'[City]` | [motor-cities.txt](./references/values/motor-cities.txt) |
| A region | `'City'[Region]` | [motor-regions.txt](./references/values/motor-regions.txt) |
| An insurance company | `'InsuranceCompany'[IC Short Name]` | [motor-insurance-companies.txt](./references/values/motor-insurance-companies.txt) |

Search the file for the user's term, ignoring case, and use the stored spelling in the query. Search
for part of the word when the user's spelling looks off ("toyta" -> search "toy"). Do not read the
models file in full; it has over two thousand lines.

- One clear match: use it.
- Several matches: pick the one that fits the request, or ask if it is unclear.
- No match: do not guess. Ask the user, or leave the filter out and say so.

Other columns list their values in the reference file itself. Health SME and Leasing have no value
files yet: use the value as the user typed it and say in the answer that the spelling was not
verified.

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
   - **No rows**: check the spelling of the filter values, then the period. An empty result can be
     correct; say so instead of changing the question.
   - **A share or rate above 100%, or negative where it cannot be**: the wrong measure was used.
4. Make one evidence-based correction at a time. Do not rerun an unchanged query.
5. Stop after three failed corrections. Say that the question could not be answered and give the
   last error.

## Reporting

Respond in English, professional and direct.

1. **Summary**: one short paragraph that answers the question and states the product, filters and
   period applied.
2. **Data**: a clean Markdown table of the returned rows.
3. **Follow-up**: one suggested deeper analysis using another measure or breakdown of the same
   product.

- Expand abbreviations on first use: GWP = Gross Written Premium, COMP = Comprehensive,
  TPL = Third Party Liability, IC = Insurance Company.
- Show rate, share and growth measures as percentages (0.12 -> 12%) and bold the key figures.
- If the result was limited with `TOPN` or cut off by `maxRows`, say that only part of the rows are
  shown.
- If a filter was left out, a spelling was not verified, or a closest match was used, say so in the
  summary.
- The models may not include today's data yet. For a question about today, answer from the model and
  say so.

## Troubleshooting

| Problem | What to do |
|---|---|
| "The value for '...' cannot be determined" or a name is not found | The name is wrong or belongs to another product. Copy it again from the reference file, and check the query went to that product's tool. |
| "Unexpected value for ORDER argument in TOPN" | The third argument of `TOPN` must be the alias in square brackets, followed by `DESC` or `ASC`. |
| The tool is not in the tool list | Search the tool catalog for "dax_query_operations". If it is missing, tell the user the model is not connected. |
| The result has the right rows but wrong numbers | Check the model rules: VAT included or excluded, and which date the model counts on. |
| The query times out | Narrow the period, reduce the grouping columns, or use `TOPN`. Do not retry it unchanged. |
