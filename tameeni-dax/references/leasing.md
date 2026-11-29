# Leasing semantic layer

Model: `Leasing_Model`. DAX tool: `pbi_leasing-dax_query_operations`.

Use only the tables, columns and measures listed here. Copy every name character by character, including spaces, symbols and spelling as written.

## Contents

- [Model rules](#model-rules)
- [Tables](#tables)
- [Columns](#columns)
- [Measures](#measures)

## Model rules

- In this model [GWP] is VAT INCLUDED. When the user says GWP without mentioning VAT use [GWP (without vat)]; when they ask for VAT included use [GWP].
- Quote price measures ([Avg Quote GWP], [Min Quote GWP] and similar) are VAT excluded.
- 'Dates' follows the purchase date for policies and the request date for quotes. Measures named 'per Created Date', 'per Cancelled Date' or 'per Cancelled Request Date' switch the date on their own; do not add USERELATIONSHIP.
- A contract is the lease agreement and can carry several policies over its life. Use the contract measures for contracts and the policy measures for policies.
- Policy measures use the 'Events' table and quote measures use the 'Quotes' table. Both can be split by lessor, insurance company, vehicle, city, customer and the bin tables.
- Measures ending in % that are named after a count or amount (for example [# Policies %]) return the share of the total across the current breakdown.
- Never return individual customers. Answers are aggregated figures only.

## Tables

- 'DAX Measures': Holds the pre calculated measures. They are metrics, not columns: use them only as name/expression pairs, never in group by or filters.
- 'Events': Fact table, one row per leasing insurance request; purchased ones are policies.
- 'Quotes': Quotes returned by insurance companies for each request. 'QuoteDeductibles': price of each quote per deductible option.
- 'Lessors', 'LessorTypes': The leasing company (lessor) and its type.
- 'Dates': Calendar. 'Times': time of day.
- 'InsuranceCompanies', 'PolicyTypes', 'QuotationTypes', 'Cities', 'Vehicles', 'Customers', 'RepairMethods', 'Features': Dimensions.
- 'SumInsuredBins', 'SumInsuredBinsV2', 'CustomerAgeBins', 'VehicleAgeBins', 'DeductibleAmounts', 'NCDFreeYears': Ready-made bands shared by policies and quotes.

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

### 'Lessors'

- `'Lessors'[Lessor]`: Leasing company (lessor) name.
- `'Lessors'[Company]`: Company group the lessor belongs to.
- `'Lessors'[Custom Lessor Type]`: Business grouping of lessors.
- `'Lessors'[Source]`: Source system of the lessor.

### 'LessorTypes'

- `'LessorTypes'[Lessor Type]`: Lessor type. Values: [TRIA], [IHC], [Tameeni].

### 'InsuranceCompanies'

- `'InsuranceCompanies'[IC]`: Insurance company full name in English.
- `'InsuranceCompanies'[ICShort]`: Insurance company short name.

### 'PolicyTypes'

- `'PolicyTypes'[Policy Type]`: Policy type. Values: [New Policy], [Renewal].

### 'QuotationTypes'

- `'QuotationTypes'[Quotation Type]`: Type of quotation.

### 'Cities'

- `'Cities'[City]`: City name in English.
- `'Cities'[Region]`: Region name in English.

### 'RepairMethods'

- `'RepairMethods'[Repair Method]`: Repair method (agency or workshop).

### 'Vehicles'

- `'Vehicles'[Make]`: Vehicle make (brand).
- `'Vehicles'[Model]`: Vehicle model.
- `'Vehicles'[Make-Model]`: Vehicle make and model combined.
- `'Vehicles'[Manufacture Year]`: Vehicle manufacture year.
- `'Vehicles'[Body]`: Vehicle body type.
- `'Vehicles'[Color]`: Vehicle colour.
- `'Vehicles'[Vehicle Purpose]`: Purpose the vehicle is used for.

### 'Customers'

- `'Customers'[Gender]`: Customer gender.
- `'Customers'[Marital Status]`: Customer marital status.
- `'Customers'[Nationality]`: Customer nationality.
- `'Customers'[Identity Type]`: Customer identity type.
- `'Customers'[License Years]`: Years the customer has held a driving licence.
- `'Customers'[Driving Experience (bins)]`: Driving experience in ready-made bands.

### 'CustomerAgeBins'

- `'CustomerAgeBins'[Customer Age (bins)]`: Customer age in ready-made bands. Works for policies and quotes.

### 'VehicleAgeBins'

- `'VehicleAgeBins'[Vehicle Age (bins)]`: Vehicle age in ready-made bands. Works for policies and quotes.

### 'SumInsuredBins'

- `'SumInsuredBins'[SumInsured (bins)]`: Sum insured in ready-made bands. Works for policies and quotes.

### 'SumInsuredBinsV2'

- `'SumInsuredBinsV2'[SumInsured (bins) V2]`: Sum insured in an alternative set of bands.

### 'DeductibleAmounts'

- `'DeductibleAmounts'[Deductible Amount]`: Deductible amount of the policy or of the request.

### 'NCDFreeYears'

- `'NCDFreeYears'[NCD Free Years]`: Number of claim-free years (No Claims Discount).

### 'Features'

- `'Features'[Feature]`: Feature (additional cover) included.
- `'Features'[Feature Type]`: Type of feature.

### 'Events'

- `'Events'[Policy Status]`: Current status of the policy.
- `'Events'[Policy Category]`: Category of the policy.
- `'Events'[IsCancelled]`: Boolean. TRUE when the policy was cancelled.
- `'Events'[IsStopped]`: Boolean. TRUE when the contract was stopped.
- `'Events'[IsRenewal]`: Boolean. TRUE when the policy is a renewal.
- `'Events'[Renewal Type]`: Renewal type. Values: [Migrated], [Internal].
- `'Events'[Renewal Action]`: Action taken on the renewal.
- `'Events'[IsPendingToRenewal]`: Boolean. TRUE when the policy is pending renewal.
- `'Events'[IsRenewCancelled]`: Boolean. TRUE when the renewal was cancelled.
- `'Events'[IsNajmUploaded]`: Boolean. TRUE when the policy was uploaded to Najm.
- `'Events'[IsAcknowledged]`: Boolean. TRUE when the policy was acknowledged.
- `'Events'[Tenure Months]`: Lease tenure in months.
- `'Events'[Contract Duration]`: Duration of the lease contract.
- `'Events'[Driving Percentage]`: Driving percentage declared for the driver.
- `'Events'[Customer Age]`: Customer age in years at the request.
- `'Events'[VehicleAge]`: Vehicle age in years at the request.
- `'Events'[SumInsured]`: Sum insured of the individual policy. Use only for custom brackets; for totals use the measures.
- `'Events'[Policy Issue TAT Minutes (bins)]`: Policy issuance turnaround time in ready-made bands.
- `'Events'[Najm Upload TAT Minutes (bins)]`: Najm upload turnaround time in ready-made bands.
- `'Events'[Shadow Balance Overall (bins)]`: Shadow balance in ready-made bands.
- `'Events'[NCDDiscount]`: No Claims Discount amount. No measure exists: use SUM.
- `'Events'[OtherDiscount]`: Other discount amount. No measure exists: use SUM.
- `'Events'[TotalDiscountWithoutVAT]`: Total discount excluding VAT. No measure exists: use SUM.
- `'Events'[PurchasedDate]`: Date the policy was purchased. Prefer 'Dates' columns for filtering.
- `'Events'[ContractStartDate]`: Lease contract start date.
- `'Events'[ContractEndDate]`: Lease contract end date.
- `'Events'[PolicyExpiryDate]`: Date the policy expires.
- `'Events'[CancelledDate]`: Date the policy was cancelled.

### 'Quotes'

- `'Quotes'[QuotationStatus]`: Status of the quotation.
- `'Quotes'[IsPurchased]`: Boolean. TRUE when the quote was purchased.
- `'Quotes'[IsAcceptedQuote]`: Boolean. TRUE when the quote was accepted.
- `'Quotes'[IsActiveQuote]`: Boolean. TRUE when the quote is still active.
- `'Quotes'[IsValidResponse]`: Boolean. TRUE when the insurance company returned a valid quote.
- `'Quotes'[IsLateResponse]`: Boolean. TRUE when the insurance company responded late.
- `'Quotes'[Competition]`: Competitive position of the quote against the other quotes of the same request.
- `'Quotes'[Difference To Winning  Category]`: Price gap between the quote and the winning quote, in bands.
- `'Quotes'[Accepted Deductible Amount]`: Deductible option that was accepted.

### 'QuoteDeductibles'

- `'QuoteDeductibles'[DeductibleAmount]`: Deductible option of the quoted price.
- `'QuoteDeductibles'[Competition]`: Competitive position of the price for that deductible option.
- `'QuoteDeductibles'[DifferenceToWinningCategory]`: Price gap to the winning price for that deductible option, in bands.

## Measures

All measures live in `'DAX Measures'`. Reference a measure as `[Measure name]`, and only as a name/expression pair, never as a group-by column or filter.

- `[# Policies]`: Policy count: number of purchased leasing policies.
- `[GWP]`: Gross Written Premium INCLUDING VAT for purchased policies.
- `[GWP (without vat)]`: Gross Written Premium excluding VAT. Default when the user says GWP.
- `[# Policies %]`: Share of total policies. Ratio: show as a percentage.
- `[# Policies - PY]`: Policy count for the same period one year earlier.
- `[# Queries]`: Number of insurance requests created, counted on the created date.
- `[# Quotes]`: Number of quotes returned by insurance companies.
- `[# Quotes %]`: Share of total quotes. Ratio: show as a percentage.
- `[GWP %]`: Share of total GWP. Ratio: show as a percentage.
- `[# Queries %]`: Share of total requests. Ratio: show as a percentage.
- `[# Policies Growth per Year %]`: Change in policy count versus the same period last year. Ratio: show as a percentage.
- `[GWP Growth per Year %]`: GWP growth versus the same period last year. Ratio: show as a percentage.
- `[GWP - PY]`: GWP (VAT included) for the same period one year earlier.
- `[# Policies Growth per Month %]`: Change in policy count versus the previous month. Ratio: show as a percentage.
- `[GWP - PM]`: GWP (VAT included) one month earlier.
- `[# Policies - PM]`: Policy count one month earlier.
- `[GWP Growth per Month %]`: GWP growth versus the previous month. Ratio: show as a percentage.
- `[# Policies - PQ]`: Policy count one quarter earlier.
- `[GWP - PQ]`: GWP (VAT included) one quarter earlier.
- `[# Policies Growth per Quarter %]`: Change in policy count versus the previous quarter. Ratio: show as a percentage.
- `[GWP Growth per Quarter %]`: GWP growth versus the previous quarter. Ratio: show as a percentage.
- `[Avg GWP]`: Average GWP per policy, VAT included.
- `[Avg SumInsured]`: Average sum insured per policy.
- `[Total SumInsured]`: Total sum insured of purchased policies (total vehicle value).
- `[Max SumInsured]`: Largest sum insured.
- `[Revenue]`: Revenue: commission earned on purchased policies.
- `[# Contracts]`: Distinct lease contracts, counted on the contract start date.
- `[# Contracts Expired in Selected Period]`: Contracts that ended within the selected period, counted on the contract end date.
- `[# Contracts Expired]`: Contracts whose end date has passed.
- `[Revenue %]`: Share of total revenue. Ratio: show as a percentage.
- `[# Unique Customers]`: Distinct customers with policies or requests.
- `[# Unique Customers Lessor]`: Distinct customer and lessor combinations.
- `[# Cumulative Customers]`: Running total of distinct customers up to the end of the selected period.
- `[# Cumulative Customers Lessor]`: Running total of distinct customer and lessor combinations.
- `[# Unique Customers per Created Date]`: Distinct customers by the request created date.
- `[# Unique Customers Lessor per Created Date]`: Distinct customer and lessor combinations by the request created date.
- `[# Cumulative Customers per Created Date]`: Running total of distinct customers by the request created date.
- `[# Cumulative Customers Lessor per Created Date]`: Running total of customer and lessor combinations by the request created date.
- `[Clawback Revenue]`: Commission clawed back on cancelled policies, counted on the purchase date.
- `[Net Revenue]`: Net revenue: commission after clawback.
- `[Endorsment GWP]`: GWP from endorsements.
- `[Endrosment Revenue]`: Commission from endorsements.
- `[# Policies - Cancelled]`: Cancelled policies, counted on the purchase date.
- `[Taxable Amount]`: Taxable amount of policies.
- `[Feature Taxable Amount]`: Taxable amount of policy features.
- `[# Policies - Cancelled per Cancelled Date]`: Cancelled policies, counted on the cancellation date.
- `[Clawback Revenue per Cancelled Date]`: Commission clawed back, counted on the cancellation date.
- `[Net Revenue per Cancelled Date]`: Revenue minus the clawback counted on the cancellation date.
- `[# Policies - New Policy]`: Policies of type New Policy.
- `[# Policies - Renewal]`: Policies of type Renewal.
- `[# Contracts Stopped]`: Contracts that were stopped, counted on the policy expiry date.
- `[# Contracts Cancelled]`: Contracts that were cancelled, counted on the cancellation date.
- `[Min GWP]`: Smallest policy GWP, VAT included.
- `[Max GWP]`: Largest policy GWP, VAT included.
- `[Median GWP]`: Median policy GWP, VAT included.
- `[Avg Min Quote GWP]`: Average of the cheapest quote per request, VAT excluded.
- `[Avg Quote SumInsured]`: Average sum insured on quotes.
- `[Min Quote GWP]`: Lowest quoted price, VAT excluded.
- `[Avg Quote GWP]`: Average quoted price, VAT excluded.
- `[Max Quote GWP]`: Highest quoted price, VAT excluded.
- `[Median Quote GWP]`: Median quoted price, VAT excluded.
- `[Shadow Balance]`: Shadow balance amount.
- `[# Queries - Quote]`: Number of distinct requests that received at least one quote.
- `[Avg Quote Deductible Base Premium]`: Average base premium across quote deductible options.
- `[Min Quote Deductible Base Premium]`: Lowest base premium across quote deductible options.
- `[Max Quote Deductible Base Premium]`: Highest base premium across quote deductible options.
- `[Median Quote Deductible Base Premium]`: Median base premium across quote deductible options.
- `[Avg Quote Deductible Discount]`: Average discount across quote deductible options.
- `[Min Quote Deductible Discount]`: Lowest discount across quote deductible options.
- `[Max Quote Deductible Discount]`: Highest discount across quote deductible options.
- `[Median Quote Deductible Discount]`: Median discount across quote deductible options.
- `[# Endrosments]`: Number of endorsements on purchased policies.
- `[# Quotes - Valid Response]`: Quotes with a valid response from the insurance company.
- `[# Quotes - Invalid Response]`: Quotes with an invalid or missing response.
- `[Response Rate %]`: Insurance company response rate: valid quotes divided by all quotes. Ratio: show as a percentage.
- `[Policy Insurance Rate %]`: Insurance rate: GWP without VAT divided by total sum insured. Ratio: show as a percentage.
- `[Avg GWP (without vat)]`: Average GWP per policy, VAT excluded.
- `[# Quotes - Active]`: Quotes that are still active (not expired).
- `[# Quotes - Active Non-Converted]`: Active quotes that have not been purchased.
- `[# Unique Customers IDVehicle - Quotes]`: Distinct customer and vehicle combinations that received quotes.
- `[# Unique Customers IDVehicle]`: Distinct customer and vehicle (make, model, year) combinations in requests.
- `[# Quotes - Accepted]`: Quotes accepted by the lessor or customer.
- `[Avg Quote Deductible GWP (without vat)]`: Average quoted price across deductible options, VAT excluded. Split by 'QuoteDeductibles'[DeductibleAmount].
- `[Min Quote Deductible GWP (without vat)]`: Lowest quoted price across deductible options, VAT excluded.
- `[Max Quote Deductible GWP (without vat)]`: Highest quoted price across deductible options, VAT excluded.
- `[Median Quote Deductible GWP (without vat)]`: Median quoted price across deductible options, VAT excluded.
- `[Quotes - Accepted Insurance Rate %]`: Insurance rate of accepted quotes: quote GWP without VAT divided by sum insured. Ratio: show as a percentage.
- `[# Unique Customers IDVehicle - Active Non-Converted - Quotes]`: Distinct customer and vehicle combinations with an active quote that has not been purchased.
- `[# Quotes - Accepted Active Non-Converted]`: Accepted quotes that are still active and not yet purchased.
- `[# Unique Customers IDVehicle - Accepted Active Non-Converted - Quotes]`: Distinct customer and vehicle combinations with an accepted, active quote that has not been purchased.
- `[Avg Quote Deductible GWP (without vat) - Accepted]`: Average quoted price across deductible options for accepted quotes.
- `[Avg Quote SumInsured - Accepted]`: Average sum insured on accepted quotes.
- `[Special Discount Amount]`: Special discount amount on policies.
- `[Special Discount Taxable Amount]`: Taxable amount of the special discount on policies.
- `[Avg Special Discount %]`: Average special discount percentage on policies. Ratio: show as a percentage.
- `[Quote Deductible Special Discount Amount]`: Special discount amount on quote deductible options.
- `[Quote Deductible Special Discount Taxable Amount]`: Taxable amount of the special discount on quote deductible options.
- `[Avg Quote Deductibles Special Discount %]`: Average special discount percentage on quote deductible options. Ratio: show as a percentage.
- `[# Policies - has Special Discount]`: Policies that received a special discount.
- `[Avg Policy Issue TAT (min)]`: Average policy issuance turnaround time in minutes.
- `[Avg Najm Upload TAT (min)]`: Average turnaround time to upload the policy to Najm, in minutes.
- `[Quotes - Accepted Success Rate %]`: Conversion of accepted quotes: policies (by created date) divided by accepted quotes. Ratio: show as a percentage.
- `[# Policies per Created Date]`: Policy count by the date the request was created instead of the purchase date.
- `[Quotes - Acceptance Ratio %]`: Accepted quotes divided by requests. Ratio: show as a percentage.
- `[Avg Quote GWP (without vat) - Accepted]`: Average price of accepted quotes, VAT excluded.
- `[Avg Quote Deductible 5000 GWP (without vat)]`: Average quoted price for the 5000 deductible option.
- `[Min Policy Issue TAT (min)]`: Shortest policy issuance turnaround time in minutes.
- `[Max Policy Issue TAT (min)]`: Longest policy issuance turnaround time in minutes.
- `[Min Najm Upload TAT (min)]`: Shortest Najm upload turnaround time in minutes.
- `[Max Najm Upload TAT (min)]`: Longest Najm upload turnaround time in minutes.
- `[# Policies - Renewal Migrated]`: Renewal policies with renewal type Migrated.
- `[# Policies - Renewal Internal]`: Renewal policies with renewal type Internal.
- `[Admin Fee]`: Administration fees.
- `[Refunded Amount (without vat)]`: Amount refunded on cancelled policies, VAT excluded.
- `[# Policies - Cancelled per Cancelled Request Date]`: Cancelled policies, counted on the cancellation request date.
- `[Refunded Amount (with vat)]`: Amount refunded on cancelled policies, VAT included.
- `[Refunded Vat Amount]`: VAT part of the refunded amount.
- `[Refunded Amount (without vat) per Cancelled Date]`: Refunded amount without VAT, counted on the cancellation date.
- `[Refunded Amount (with vat) per Cancelled Date]`: Refunded amount with VAT, counted on the cancellation date.
