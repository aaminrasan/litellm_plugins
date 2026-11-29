# Health SME semantic layer

Model: `HealthSME_Model`. DAX tool: `pbi_healthsme-dax_query_operations`.

Use only the tables, columns and measures listed here. Copy every name character by character, including spaces, symbols and spelling as written.

## Contents

- [Model rules](#model-rules)
- [Tables](#tables)
- [Columns](#columns)
- [Measures](#measures)

## Model rules

- There is no plain [GWP] measure. When the user says GWP without mentioning VAT use [GWP (without vat)]; when they ask for VAT included use [GWP (with vat)].
- 'Dates' follows the payment completed (purchase) date. [# Queries] and the customer measures switch to the created date on their own; do not add USERELATIONSHIP.
- A transaction is any purchased event. [# Policies] counts new policy purchases only, [# Additions] counts member additions to an existing policy.
- Member attributes (gender, age, nationality, class of each member) live in 'EventMembers'. Use the '- Breakdown' measures or [# Members - Unique] with them. Amount measures such as GWP cannot be split by member attributes.
- Measures ending in % (for example [# Policies %]) return the share of the total across the current breakdown.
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
- `'Dates'[Quarter]`: Quarter label.
- `'Dates'[Year-Quarter]`: Year and quarter label.
- `'Dates'[MonthNo]`: Month number (1-12).
- `'Dates'[Month]`: Short month name.
- `'Dates'[MonthFull]`: Full month name.
- `'Dates'[Year-Month]`: Year and month label, useful for monthly trends across years.
- `'Dates'[Week]`: Week of the year label.
- `'Dates'[DayNo]`: Day of the month (1-31).
- `'Dates'[Day]`: Name of the day of the week.
- `'Dates'[WeekDay]`: Day of the week number (1-7).

### 'Times'

- `'Times'[Hour Int]`: Hour of the day (0-23).

### 'EventTypes'

- `'EventTypes'[Event Type]`: Type of event: new policy or member addition.

### 'PolicyStatuses'

- `'PolicyStatuses'[Policy Status]`: Current status of the policy.

### 'FlowTypes'

- `'FlowTypes'[Flow Type]`: Purchase flow type.

### 'InsuranceCompanies'

- `'InsuranceCompanies'[IC]`: Insurance company name in English. Use this column for any insurance company breakdown or filter.

### 'Products'

- `'Products'[Product]`: Insurance product name.
- `'Products'[Product Type]`: Type of the insurance product.

### 'Cities'

- `'Cities'[City]`: City name in English.
- `'Cities'[Region]`: Region name in English.

### 'Events'

- `'Events'[Payment Gateway]`: Payment gateway used.
- `'Events'[Payment Type]`: Payment method used.
- `'Events'[Compulsory]`: Whether the policy is compulsory insurance, as a label.
- `'Events'[IsCompulsory]`: Boolean. TRUE when the policy is compulsory insurance.
- `'Events'[IsRenewalCustomer]`: Boolean. TRUE when the customer is renewing.
- `'Events'[CustomerPolicyRank]`: Sequence of the policy for the customer: 1 = first policy, 2 = second, and so on.
- `'Events'[Classes]`: Combination of insurance classes on the transaction.
- `'Events'[ClassesCustom]`: Grouped combination of insurance classes on the transaction.
- `'Events'[ClassesCount]`: Number of different insurance classes on the transaction.
- `'Events'[Policy Members Count]`: Number of members on the policy.
- `'Events'[Policy Member Count (bins)]`: Policy members count in ready-made bands (company size).
- `'Events'[Policy Members Count (bins) V2]`: Policy members count in an alternative set of bands.
- `'Events'[Member Count (bins)]`: Transaction members count in ready-made bands.
- `'Events'[PolicyExpiryDate]`: Date the policy expires.
- `'Events'[PaymentCompletedDate]`: Date the payment was completed. Prefer 'Dates' columns for filtering.
- `'Events'[CreatedDate]`: Date the event was created.

### 'EventClasses'

- `'EventClasses'[Class]`: Insurance class of the members.
- `'EventClasses'[Class Category]`: Category of the insurance class.

### 'EventMembers'

- `'EventMembers'[Gender]`: Member gender.
- `'EventMembers'[Member Age]`: Member age in years.
- `'EventMembers'[Member Age (bins)]`: Member age in ready-made bands.
- `'EventMembers'[Nationality]`: Member nationality.
- `'EventMembers'[Marital Status]`: Member marital status.
- `'EventMembers'[Member Type]`: Type of member (for example employee or dependent).
- `'EventMembers'[Class]`: Insurance class of the member.
- `'EventMembers'[Class Category]`: Category of the member's insurance class.
- `'EventMembers'[Identity Type]`: Member identity type.
- `'EventMembers'[Identity Document Type]`: Member identity document type.
- `'EventMembers'[Job]`: Member job.

### 'Quotes'

- `'Quotes'[IsValidResponse]`: Boolean. TRUE when the insurance company returned a valid quote.
- `'Quotes'[IsLateResponse]`: Boolean. TRUE when the insurance company responded late.

### 'DeclarationQuestions'

- `'DeclarationQuestions'[Question]`: Health declaration question.
- `'DeclarationQuestions'[Question Type]`: Type of health declaration question.

### 'DeclarationAnswers'

- `'DeclarationAnswers'[Answer]`: Health declaration answer.
- `'DeclarationAnswers'[Answer Type]`: Type of health declaration answer.
- `'DeclarationAnswers'[Answer Parent]`: Parent group of the answer.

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
