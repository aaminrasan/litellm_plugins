# DAX rules

Rules for writing DAX queries against the Tameeni models. They apply to all three products. Names
in the examples are Motor names; take the real ones from the product's reference file.

## Contents

- [Query shape](#query-shape)
- [Names](#names)
- [Filters](#filters)
- [Top and bottom N](#top-and-bottom-n)
- [Dates](#dates)
- [Comparisons and growth](#comparisons-and-growth)
- [Bands and buckets](#bands-and-buckets)
- [Text columns that hold numbers](#text-columns-that-hold-numbers)
- [Row limits](#row-limits)
- [Common mistakes](#common-mistakes)

## Query shape

```dax
EVALUATE
SUMMARIZECOLUMNS(
    <group-by columns>,          -- 1. zero or more columns to group by
    <filter tables>,             -- 2. zero or more filters
    "<Alias>", <expression>      -- 3. name/expression pairs, always last
)
ORDER BY [<Alias>] DESC          -- optional
```

- The order of the three parts is fixed. A filter placed after a name/expression pair is an error.
- With no group-by column the result is a single row.
- `SUMMARIZECOLUMNS` drops rows where every measure is blank, so groups with no data do not appear.
- `EVALUATE` needs a table. To return one value, wrap it: `EVALUATE ROW("Alias", [Measure])`.
- For steps, use one `DEFINE` block with `VAR` or `MEASURE` declarations and no commas between them,
  followed by `EVALUATE`.

## Names

- Columns: `'Table'[Column]`, always with the table.
- Measures: `[Measure]`. They all live in `'DAX Measures'`, which is not a table to group or filter
  by.
- Aliases: descriptive, in double quotes where they are declared ("Gross Written Premium"), in
  square brackets where they are used ([Gross Written Premium]).
- Names can contain spaces, `#`, `%`, brackets and unusual spelling. Copy them exactly.

## Filters

Use `TREATAS` to filter on listed values:

```dax
TREATAS({2026}, 'Dates'[Year])
TREATAS({"Comp"}, 'Policies'[EventType])
TREATAS({"Toyota", "Hyundai"}, 'Make'[MakeUnified])
TREATAS({TRUE}, 'Policies'[IsLuxuryCar])
```

- Several values in one `TREATAS` mean "any of these".
- Several `TREATAS` arguments mean "all of these conditions".
- Match the column's type: numbers without quotes, text in double quotes, `TRUE`/`FALSE` for
  booleans. A flag stored as a number is filtered with `{1}` or `{0}`; the reference file says which.

For a range, filter the column's own values:

```dax
FILTER(ALL('Dates'[Year]), 'Dates'[Year] >= 2024 && 'Dates'[Year] <= 2026)
```

## Top and bottom N

```dax
EVALUATE
TOPN(
    10,
    SUMMARIZECOLUMNS(
        'City'[City],
        TREATAS({2026}, 'Dates'[Year]),
        "Number of Policies", [# Policies]
    ),
    [Number of Policies], DESC
)
ORDER BY [Number of Policies] DESC
```

- `TOPN` picks the rows but does not sort them. Always add the matching `ORDER BY`.
- `DESC` gives the top, `ASC` the bottom.
- The ranking alias goes in square brackets. In quotes it is a text constant: the query runs and the
  rows come back unranked.

## Dates

- Each model has a calendar table. The reference file's model rules say which date it follows.
- Filter a period with the calendar columns (year, quarter, month number), not with text matching.
- For a specific day or a relative period, write the date as a literal: `DATE(2026, 11, 29)`.
  Work the date out from today's date in the conversation.
- Do not use the `QUARTER` function. Filter the quarter column with its listed values.
- A period that includes today may be incomplete, because the models are refreshed on a schedule.

```dax
-- a specific day
TREATAS({DATE(2026, 11, 23)}, 'Dates'[Date])

-- the last 30 days
FILTER(ALL('Dates'[Date]), 'Dates'[Date] > DATE(2026, 10, 30) && 'Dates'[Date] <= DATE(2026, 11, 29))
```

## Comparisons and growth

- Use a listed growth or previous-period measure when one exists. They already apply the right date
  logic.
- Otherwise put the two periods side by side with `CALCULATE` and a calendar function:

```dax
EVALUATE
SUMMARIZECOLUMNS(
    'Dates'[MonthNo],
    TREATAS({2026}, 'Dates'[Year]),
    "GWP", [GWP],
    "GWP Last Year", CALCULATE([GWP], SAMEPERIODLASTYEAR('Dates'[Date]))
)
ORDER BY 'Dates'[MonthNo]
```

- Time intelligence functions take the calendar's date column, not a year or month column.

## Bands and buckets

Use a ready-made "(bins)" column when the reference file lists one. Build bands in the query only
when none exists:

```dax
DEFINE
    VAR _Banded =
        ADDCOLUMNS(
            SUMMARIZECOLUMNS('Policies'[VehicleAge], "Policies", [# Policies]),
            "Band", SWITCH(TRUE(),
                VALUE('Policies'[VehicleAge]) <= 3, "0-3 years",
                VALUE('Policies'[VehicleAge]) <= 7, "4-7 years",
                "8+ years"),
            "Sort", SWITCH(TRUE(),
                VALUE('Policies'[VehicleAge]) <= 3, 1,
                VALUE('Policies'[VehicleAge]) <= 7, 2,
                3)
        )
EVALUATE
GROUPBY(_Banded, [Band], [Sort], "Policies", SUMX(CURRENTGROUP(), [Policies]))
ORDER BY [Sort]
```

- Add a numeric sort column so the bands stay in order.
- Do not nest `GENERATE` or `ROW` inside `SUMMARIZECOLUMNS`.
- Do not reference a variable as `_Var[Column]` inside `SUMMARIZECOLUMNS`.
- Only additive measures (counts, amounts) can be summed across bands this way. Rates and distinct
  counts cannot.

## Text columns that hold numbers

When a column description says it is stored as text, wrap it in `VALUE()` before any comparison or
arithmetic: `VALUE('Policies'[CustomerAge]) >= 30`.

## Row limits

- A grouped query returns every group unless it is bounded. Before grouping by a column with many
  values (model, city, a date), either add `TOPN` or filter the period.
- Keep answers readable: when a breakdown would exceed about 36 rows, return the top 36 by the main
  measure and say that only those are shown.

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| Alias in quotes in `TOPN` or `ORDER BY` | Runs, but rows are not ranked | Use `[Alias]` |
| Measure used as a group-by column or filter | Error about a column that cannot be found | Measures go only in name/expression pairs |
| Filter placed after a name/expression pair | Syntax error | Group-by, then filters, then pairs |
| Name copied with a missing dot, space or symbol | "The value for '...' cannot be determined" | Copy the name again from the reference file |
| Query sent to another product's tool | Names "cannot be determined" although they are spelled correctly | Use the tool listed for that product |
| Grouping by a column with no data or no relationship | One blank row with the whole total, or the same value on every row | Choose another column; check the model rules |
| Rebuilding a measure with `SUM` over a column | Figures differ from the dashboards | Use the listed measure |
| `EVALUATE [Measure]` | Error: a table is expected | `EVALUATE ROW("Alias", [Measure])` |
| `QUARTER()`, `TODAY()` used for periods | Wrong or shifting results | Filter the calendar columns; write dates as `DATE(y, m, d)` |
| Summing a rate or a distinct count across groups | Totals that are too high | Query the measure at the level you need instead |
