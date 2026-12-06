# Health SME semantic layer

Model: `HealthSME_Model`. DAX tool: `pbi_healthsme-dax_query_operations`.

Use only the tables, columns and measures listed here. Copy every name character by character, including spaces, symbols and spelling as written.

## Contents

- [Before you answer](#before-you-answer)
- [Model rules](#model-rules)
- [Tables](#tables)
- [Columns](#columns)
- [Measures](#measures)
- [Derived metrics](#derived-metrics)

## Before you answer

These splits change almost every figure in this model. Check each one against the question. If the question does not settle it, follow the ambiguity rules in SKILL.md: show the variants side by side, or ask.

- New policy or addition? Almost every figure splits by 'EventTypes'[Event Type]. [# Policies] counts new policies only, [# Additions] member additions only, [# Transactions] both. [# Queries] counts requests of both types unless it is filtered.
- With or without VAT? There is no plain GWP measure.
- Which member count? [# Members] for transactions, [# Policy Members] for new policies only, the '- Breakdown' measures when splitting by member attributes.
- Which date? Queries and customers are counted on the created date, purchases on the payment completed date. A ratio of the two mixes both dates when a period is applied.

## Model rules

- There is no plain [GWP] measure. When the user says GWP without mentioning VAT use [GWP (without vat)]; when they ask for VAT included use [GWP (with vat)].
- 'Dates' follows the payment completed (purchase) date. [# Queries] and the customer measures switch to the created date on their own; do not add USERELATIONSHIP.
- A transaction is any purchased event. [# Policies] counts new policy purchases only, [# Additions] counts member additions to an existing policy.
- Member attributes (gender, age, nationality, class of each member) live in 'EventMembers'. Use the '- Breakdown' measures or [# Members - Unique] with them. Amount measures such as GWP cannot be split by member attributes.
- Measures ending in % (for example [# Policies %]) return the share of the total across the current breakdown.
- Many columns contain a blank value for records where the attribute is unknown. A blank row in a breakdown is normal; keep it and label it as not specified.
- Never return individual members or customers. Answers are aggregated figures only.

## Tables

- 'DAX Measures': Holds the pre calculated measures. They are metrics, not columns: use them only as name/expression pairs, never in group by or filters.
- 'Events': Fact table, one row per event (a policy purchase or a member addition).
- 'EventMembers': One row per insured member of a purchased event, with member attributes.
- 'EventClasses': Members count and amount per insurance class within each event.
- 'Quotes': Quotes returned by insurance companies.
- 'Dates': Calendar. 'Times': time of day.
- 'InsuranceCompanies', 'Products', 'Cities', 'EventTypes', 'PolicyStatuses', 'FlowTypes': Dimensions.
- 'EventMemberDeclarations', 'DeclarationQuestions', 'DeclarationAnswers': Health declaration answers per member.

## Columns

Reference a column as `'Table'[Column]`.


### 'Dates'

- `'Dates'[Date]`: Date at day grain. Use for a specific day, a date range, or time intelligence.
- `'Dates'[Year]`: 4-digit calendar year.
- `'Dates'[Quarter]`: Quarter label. Values: [Q1], [Q2], [Q3], [Q4].
- `'Dates'[Year-Quarter]`: Year and quarter label. Format [2019-Q3], from 2019-Q3 to 2026-Q4.
- `'Dates'[MonthNo]`: Month number (1-12).
- `'Dates'[Month]`: Short month name. Values: [Jan], [Feb], [Mar], [Apr], [May], [Jun], [Jul], [Aug], [Sep], [Oct], [Nov], [Dec].
- `'Dates'[MonthFull]`: Full month name.
- `'Dates'[Year-Month]`: Year and month label, useful for monthly trends across years.
- `'Dates'[Week]`: Week of the year label.
- `'Dates'[DayNo]`: Day of the month (1-31).
- `'Dates'[Day]`: Name of the day of the week.
- `'Dates'[WeekDay]`: Day of the week number (1-7).

### 'Times'

- `'Times'[Hour Int]`: Hour of the day (0-23).

### 'EventTypes'

- `'EventTypes'[Event Type]`: Type of event: new policy or member addition. Values: [Addition], [New Policy].

### 'PolicyStatuses'

- `'PolicyStatuses'[Policy Status]`: Current status of the policy. Values: [Active], [Expired].

### 'FlowTypes'

- `'FlowTypes'[Flow Type]`: Purchase flow type. Values: [Core], [Gold].

### 'InsuranceCompanies'

- `'InsuranceCompanies'[IC]`: Insurance company name in English. Use this column for any insurance company breakdown or filter. 31 stored values. Look the name up in values/insurance-companies.md.

### 'Products'

- `'Products'[Product]`: Insurance product name. 57 stored values. Look the name up in values/health-sme-products.md.
- `'Products'[Product Type]`: Type of the insurance product. Values: [Essential], [Executive], [Premium], [Smart], [Standard].

### 'Cities'

- `'Cities'[City]`: City name in English. 191 stored values. Look the name up in values/cities.md.
- `'Cities'[Region]`: Region name in English. Values: [Al-Jouf], [Asir], [Baha], [Eastern], [Hail], [Jizan], [Madinah], [Makkah], [Najran], [Northern Border], [Qasim], [Riyadh], [Tabouk].

### 'Events'

- `'Events'[Payment Gateway]`: Payment gateway used. Values: [ARB], [Edaat], [HyperPay], [Payfort], [Tamara], [TAP], [Unknown].
- `'Events'[Payment Type]`: Payment method used. Values: [BASEETA], [MADA], [MASTERCARD], [SADADDirectBiller], [Tamara], [Unknown], [VISA].
- `'Events'[Compulsory]`: Whether the policy is compulsory insurance, as a label. Values: [Compulsory], [Noncomplusory]. Copy the spelling exactly, including [Noncomplusory].
- `'Events'[IsCompulsory]`: Boolean. TRUE when the policy is compulsory insurance.
- `'Events'[IsRenewalCustomer]`: Boolean. TRUE when the customer is renewing.
- `'Events'[CustomerPolicyRank]`: Sequence of the policy for the customer: 1 = first policy, 2 = second, and so on.
- `'Events'[Classes]`: Combination of insurance classes on the transaction. Classes joined by commas with no spaces, for example [A], [B,A], [B,A,VIP]. 31 combinations exist.
- `'Events'[ClassesCustom]`: Grouped combination of insurance classes on the transaction. Values: [A], [B], [Basic], [C], [Combined], [VIP].
- `'Events'[ClassesCount]`: Number of different insurance classes on the transaction.
- `'Events'[Policy Members Count]`: Number of members on the policy.
- `'Events'[Policy Member Count (bins)]`: Policy members count in ready-made bands (company size). Each band is labelled by its upper limit, for example [< 10], [< 25], [< 100]. The labels are text, so they sort alphabetically, not by size.
- `'Events'[Policy Members Count (bins) V2]`: Policy members count in an alternative set of bands. Values: [1-5], [6-10], [11-15], [16-20], [21-25], [26-50], [51-100], [101-250], [251+].
- `'Events'[Member Count (bins)]`: Transaction members count in ready-made bands. Each band is labelled by its upper limit, for example [< 10], [< 25], [< 100]. The labels are text, so they sort alphabetically, not by size.
- `'Events'[PolicyExpiryDate]`: Date the policy expires.
- `'Events'[PaymentCompletedDate]`: Date the payment was completed. Prefer 'Dates' columns for filtering.
- `'Events'[CreatedDate]`: Date the event was created.

### 'EventClasses'

- `'EventClasses'[Class]`: Insurance class of the members. Values: [A], [B], [Basic], [C], [VIP].
- `'EventClasses'[Class Category]`: Category of the insurance class. Values: [C or Basic], [VIP or A or B].

### 'EventMembers'

- `'EventMembers'[Gender]`: Member gender. Values: [Female], [Male].
- `'EventMembers'[Member Age]`: Member age in years.
- `'EventMembers'[Member Age (bins)]`: Member age in ready-made bands. Each band is labelled by its upper limit, for example [< 10], [< 25], [< 100]. The labels are text, so they sort alphabetically, not by size.
- `'EventMembers'[Nationality]`: Member nationality. 200 stored values. Look the name up in values/nationalities.md.
- `'EventMembers'[Marital Status]`: Member marital status. Values: [Divorced], [Married], [Not Married], [Separated], [Single], [Widowed].
- `'EventMembers'[Member Type]`: Type of member (for example employee or dependent). Values: [Dependant], [Employee].
- `'EventMembers'[Class]`: Insurance class of the member. Values: [A], [B], [Basic], [C], [VIP].
- `'EventMembers'[Class Category]`: Category of the member's insurance class. Values: [C or Basic], [VIP or A or B].
- `'EventMembers'[Identity Type]`: Member identity type. Values: [Expat], [Saudi], [Visitor].
- `'EventMembers'[Identity Document Type]`: Member identity document type. Values: [Entry Visa], [Iqama], [NationalID], [New Born], [Passport].
- `'EventMembers'[Job]`: Member job. 3796 stored values. Look the name up in values/occupations.md.

### 'Quotes'

- `'Quotes'[IsValidResponse]`: Boolean. TRUE when the insurance company returned a valid quote.
- `'Quotes'[IsLateResponse]`: Boolean. TRUE when the insurance company responded late.

### 'DeclarationQuestions'

- `'DeclarationQuestions'[Question]`: Health declaration question code. Holds question codes only: [Q01] to [Q10]. To pick a question by meaning use 'DeclarationQuestions'[Question Type].
- `'DeclarationQuestions'[Question Type]`: Type of health declaration question. Values: [BMI], [Disease Type], [Height], [Is Medical Report Uploaded], [Pregnancy Status], [Weight].

### 'DeclarationAnswers'

- `'DeclarationAnswers'[Answer]`: Health declaration answer. 77 stored values. Look the name up in values/health-sme-declaration-answers.md.
- `'DeclarationAnswers'[Answer Type]`: Type of health declaration answer. Values: [BMI Category], [Disease Type], [Is Medical Report Uploaded], [Pregnancy Status].
- `'DeclarationAnswers'[Answer Parent]`: Parent group of the answer. 49 stored values. Look the name up in values/health-sme-declaration-answer-groups.md.

### 'EventMemberDeclarations'

- `'EventMemberDeclarations'[IsAnswered]`: Boolean. TRUE when the member answered the question.

## Measures

All measures live in `'DAX Measures'`. Reference a measure as `[Measure name]`, and only as a name/expression pair, never as a group-by column or filter.

- `[# Policies]`: Policy count: number of new policy purchases.
- `[GWP (with vat)]`: Gross Written Premium including VAT, for purchased transactions.
- `[GWP (without vat)]`: Gross Written Premium excluding VAT, for purchased transactions. Default when the user says GWP.
- `[# Policies %]`: Share of total policies. Ratio: show as a percentage.
- `[# Policies - PY]`: Policy count for the same period one year earlier.
- `[# Queries]`: Number of quotation requests (events created), counted on the created date.
- `[# Quotes]`: Number of quotes returned by insurance companies.
- `[# Quotes %]`: Share of total quotes. Ratio: show as a percentage.
- `[GWP (with vat) %]`: Share of total GWP (VAT included). Ratio: show as a percentage.
- `[# Queries %]`: Share of total quotation requests. Ratio: show as a percentage.
- `[# Policies Growth per Year %]`: Change in policy count versus the same period last year. Ratio: show as a percentage.
- `[GWP Growth per Year %]`: GWP growth versus the same period last year, based on GWP with VAT. Ratio: show as a percentage.
- `[GWP (with vat) - PY]`: GWP (VAT included) for the same period one year earlier.
- `[# Policies Growth per Month %]`: Change in policy count versus the previous month. Ratio: show as a percentage.
- `[GWP (with vat) - PM]`: GWP (VAT included) one month earlier.
- `[# Policies - PM]`: Policy count one month earlier.
- `[GWP Growth per Month %]`: GWP growth versus the previous month, based on GWP with VAT. Ratio: show as a percentage.
- `[# Policies - PQ]`: Policy count one quarter earlier.
- `[GWP (with vat) - PQ]`: GWP (VAT included) one quarter earlier.
- `[# Policies Growth per Quarter %]`: Change in policy count versus the previous quarter. Ratio: show as a percentage.
- `[GWP Growth per Quarter %]`: GWP growth versus the previous quarter, based on GWP with VAT. Ratio: show as a percentage.
- `[Avg GWP (with vat)]`: Average GWP per transaction, VAT included. Also called average ticket size.
- `[# Transactions]`: Number of purchased transactions: policy purchases plus member additions.
- `[Discount]`: Discount amount given on purchased transactions.
- `[VAT Amount]`: VAT amount on purchased transactions.
- `[Paid Amount]`: Amount actually paid by customers on purchased transactions.
- `[# Transactions %]`: Share of total transactions. Ratio: show as a percentage.
- `[# Additions]`: Number of member addition transactions on existing policies.
- `[# Members]`: Number of insured members on purchased transactions. Can be split by 'EventClasses'[Class].
- `[# Members - Breakdown]`: Number of member records. Use this one to split members by member attributes (gender, age, nationality, member type).
- `[# Members (A)]`: Insured members in class A.
- `[# Members (B)]`: Insured members in class B.
- `[# Members (C)]`: Insured members in class C.
- `[# Members (Basic)]`: Insured members in class Basic.
- `[# Members (VIP)]`: Insured members in class VIP.
- `[# Policies - Breakdown]`: Number of distinct purchased events among the selected members. Use with member attributes.
- `[# Members - Breakdown %]`: Share of total member records. Ratio: show as a percentage.
- `[# Policies - Breakdown %]`: Share of events among the selected members. Ratio: show as a percentage.
- `[# Members %]`: Share of total insured members. Ratio: show as a percentage.
- `[Members Amount (A)]`: Members amount for class A.
- `[Members Amount (B)]`: Members amount for class B.
- `[Members Amount (C)]`: Members amount for class C.
- `[Members Amount (Basic)]`: Members amount for class Basic.
- `[Members Amount (VIP)]`: Members amount for class VIP.
- `[# Transactions - PM]`: Transactions one month earlier.
- `[# Transactions Growth per Month %]`: Change in transactions versus the previous month. Ratio: show as a percentage.
- `[# Transactions Growth per Quarter %]`: Change in transactions versus the previous quarter. Ratio: show as a percentage.
- `[# Transactions - PQ]`: Transactions one quarter earlier.
- `[# Transactions - PY]`: Transactions for the same period one year earlier.
- `[# Transactions Growth per Year %]`: Change in transactions versus the same period last year. Ratio: show as a percentage.
- `[Revenue]`: Total revenue: Commission + Referral + Tamara Portal + Tamara Slabs (4 and 6) - Discount.
- `[Revenue %]`: Share of total revenue. Ratio: show as a percentage.
- `[Commission]`: Commission earned.
- `[Referral]`: Referral income.
- `[Tamara Portal]`: Income from the Tamara portal.
- `[Tamara Slabs (Service)-4]`: Tamara service income for the 4-installment plan.
- `[Tamara Slabs (Service)-6]`: Tamara service income for the 6-installment plan.
- `[Mazaya Discount]`: Discount given through the Mazaya programme.
- `[# Policy Members]`: Number of insured members on new policy purchases only (excludes additions).
- `[# Policy Members %]`: Share of total policy members. Ratio: show as a percentage.
- `[# Customers]`: Distinct customers (companies), counted on the created date.
- `[# Customers - Cumulative]`: Running total of distinct customers up to the end of the selected period.
- `[# Members - Unique]`: Distinct insured members.
- `[# Members - Unique - Cumulative]`: Running total of distinct insured members up to the end of the selected period.
- `[GWP (with vat) - Policies]`: GWP (VAT included) from new policy purchases only.
- `[GWP (with vat) - Additions]`: GWP (VAT included) from member additions only.
- `[Members Amount]`: Premium amount of insured members. Can be split by 'EventClasses'[Class].
- `[Members Amount %]`: Share of total members amount. Ratio: show as a percentage.
- `[Min GWP (with vat)]`: Smallest transaction GWP, VAT included.
- `[Avg GWP (without vat)]`: Average GWP per transaction, VAT excluded.
- `[Max GWP (with vat)]`: Largest transaction GWP, VAT included.
- `[Min GWP (without vat)]`: Smallest transaction GWP, VAT excluded.
- `[Max GWP (without vat)]`: Largest transaction GWP, VAT excluded.
- `[Min # Members]`: Smallest number of members in a class of a transaction.
- `[Max # Members]`: Largest number of members in a class of a transaction.
- `[Min # Policy Members]`: Smallest number of members on a policy.
- `[Max # Policy Members]`: Largest number of members on a policy.
- `[Policy Admin Fee]`: Policy administration fees.
- `[IC Discount Amount]`: Discount amount given by the insurance company.
- `[Avg Members Amount (Basic)]`: Average amount per member in class Basic.
- `[Avg Members Amount (C)]`: Average amount per member in class C.
- `[Avg Members Amount (B)]`: Average amount per member in class B.
- `[Avg Members Amount (A)]`: Average amount per member in class A.
- `[Avg Members Amount (VIP)]`: Average amount per member in class VIP.
- `[Policy Taxable Amount]`: Taxable amount of new policy purchases.
- `[Addition Member Weight]`: Member exposure in member-years for member additions only.
- `[Member Weight]`: Member exposure in member-years: members weighted by the days from payment to policy expiry, divided by 365.
- `[# Customers - New]`: Distinct customers on their first policy.
- `[# Customers - Existing]`: Distinct customers on their second or later policy.
- `[# Customers - Existing Renewal]`: Distinct customers flagged as renewal customers.
- `[# Customers - Existing Returned]`: Distinct existing customers who returned.
- `[# Customers - Active]`: Distinct customers whose policy has not expired yet.
- `[# Customers - Existing Active]`: Distinct existing customers whose policy has not expired yet.
- `[# Member Declaration Answers]`: Number of health declaration questions answered by members.
- `[# Member Declaration Questions]`: Number of health declaration questions asked: selected questions multiplied by members.
- `[Min Answer Value]`: Smallest numeric answer value in the health declarations.
- `[Max Answer Value]`: Largest numeric answer value in the health declarations.
- `[Avg Answer Value]`: Average numeric answer value in the health declarations.
- `[# Member Declaration Answers %]`: Share of health declaration questions that were answered. Ratio: show as a percentage.
- `[# Customers - New Active]`: Distinct new customers whose policy has not expired yet.

## Derived metrics

Metrics users ask for that have no measure in the model. These are proposed formulas. Present them as proposals, as SKILL.md describes: say there is no official measure, show the formula used, and offer the alternatives.

### Conversion rate

No measure exists. Proposed formulas, not confirmed by the BI team.

Building blocks: [# Queries] (requests created), [# Policies], [# Additions], [# Transactions], and 'EventTypes'[Event Type] with values [New Policy] and [Addition].

| Formula | Calculation | Meaning |
|---|---|---|
| New policy conversion | [# Policies] divided by [# Queries] filtered to New Policy | Of the requests for a new policy, how many were purchased. Usually what 'conversion rate' means. |
| Addition conversion | [# Additions] divided by [# Queries] filtered to Addition | Of the requests to add members, how many were purchased. |
| Blended conversion | [# Transactions] divided by all [# Queries] | Both request types together. |

All variants in one query:

```dax
EVALUATE
ROW(
    "New policy queries", CALCULATE([# Queries], TREATAS({"New Policy"}, 'EventTypes'[Event Type])),
    "Policies", [# Policies],
    "New policy conversion", DIVIDE([# Policies], CALCULATE([# Queries], TREATAS({"New Policy"}, 'EventTypes'[Event Type]))),
    "Addition queries", CALCULATE([# Queries], TREATAS({"Addition"}, 'EventTypes'[Event Type])),
    "Additions", [# Additions],
    "Addition conversion", DIVIDE([# Additions], CALCULATE([# Queries], TREATAS({"Addition"}, 'EventTypes'[Event Type]))),
    "All queries", [# Queries],
    "Transactions", [# Transactions],
    "Blended conversion", DIVIDE([# Transactions], [# Queries])
)
```

Never divide [# Policies] by unfiltered [# Queries]: the denominator would include addition requests. With a period filter the numerator follows the payment date and the denominator the created date; say so.

### Average members per policy

No measure exists. Proposed formula.

Building blocks: [# Policy Members], [# Policies].

| Formula | Calculation | Meaning |
|---|---|---|
| Members per new policy | [# Policy Members] divided by [# Policies] | Average group size of new policies. |

All variants in one query:

```dax
EVALUATE
ROW("Policy members", [# Policy Members], "Policies", [# Policies], "Members per policy", DIVIDE([# Policy Members], [# Policies]))
```

Use [# Policy Members], not [# Members], so additions are not counted against new policies.
