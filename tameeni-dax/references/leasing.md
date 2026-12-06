# Leasing semantic layer

Model: `Leasing_Model`. DAX tool: `pbi_leasing-dax_query_operations`.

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

- With or without VAT? In this model [GWP] includes VAT. [GWP (without vat)] excludes it.
- Contracts or policies? A contract is the lease and can carry several policies.
- Which date? Policies follow the purchase date, quotes the request date, and the cancellation measures exist per purchase date, cancellation date and cancellation request date.
- Which lessor grouping? 'Lessors'[Lessor] is the individual lessor, 'LessorTypes'[Lessor Type] and 'Lessors'[Custom Lessor Type] are two different groupings.
- Makes and models have several spellings each. Use every stored value listed on the make's or model's line in the value list.

## Model rules

- In this model [GWP] is VAT INCLUDED. When the user says GWP without mentioning VAT use [GWP (without vat)]; when they ask for VAT included use [GWP].
- Quote price measures ([Avg Quote GWP], [Min Quote GWP] and similar) are VAT excluded.
- 'Dates' follows the purchase date for policies and the request date for quotes. Measures named 'per Created Date', 'per Cancelled Date' or 'per Cancelled Request Date' switch the date on their own; do not add USERELATIONSHIP.
- A contract is the lease agreement and can carry several policies over its life. Use the contract measures for contracts and the policy measures for policies.
- Policy measures use the 'Events' table and quote measures use the 'Quotes' table. Both can be split by lessor, insurance company, vehicle, city, customer and the bin tables.
- Measures ending in % that are named after a count or amount (for example [# Policies %]) return the share of the total across the current breakdown.
- To filter the Riyadh region use TREATAS({"Riyadh", "Riyadh" & UNICHAR(160)}, 'Cities'[Region]). The stored value appears to carry an invisible trailing space.
- Many columns contain a blank value for records where the attribute is unknown. A blank row in a breakdown is normal; keep it and label it as not specified.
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
- `'Dates'[Quarter]`: Quarter label. Values: [Q1], [Q2], [Q3], [Q4].
- `'Dates'[Year-Quarter]`: Year and quarter label.
- `'Dates'[MonthNo]`: Month number (1-12).
- `'Dates'[Month]`: Short month name. Values: [Jan], [Feb], [Mar], [Apr], [May], [Jun], [Jul], [Aug], [Sep], [Oct], [Nov], [Dec].
- `'Dates'[MonthFull]`: Full month name. Values: [January], [February], [March], [April], [May], [June], [July], [August], [September], [October], [November], [December].
- `'Dates'[Year-Month]`: Year and month label, useful for monthly trends across years.
- `'Dates'[Week]`: Week of the year label.
- `'Dates'[DayNo]`: Day of the month (1-31).
- `'Dates'[Day]`: Name of the day of the week. Values: [Sunday], [Monday], [Tuesday], [Wednesday], [Thursday], [Friday], [Saturday].
- `'Dates'[WeekDay]`: Day of the week number (1-7).

### 'Times'

- `'Times'[Hour Int]`: Hour of the day (0-23).

### 'Lessors'

- `'Lessors'[Lessor]`: Leasing company (lessor) name. Values: [AlRajhi], [AlInma], [AlJabr], [ANB], [BankAlBilad], [AlJazeera], [DarEtman], [ENBD], [Emkan], [Ijarah], [Morabha], [NFH], [Raya], [RiyadBank], [SFL], [SNB], [Taajeer], [AlAoula], [Tawkelat], [Tayseer], [AlWataniya], [Yanal], [ALJ], [Nama], [Tayseer_V2], [SFC].
- `'Lessors'[Company]`: Company group the lessor belongs to. Values: [rasan], [ihc].
- `'Lessors'[Custom Lessor Type]`: Business grouping of lessors. Values: [AlRajhi], [Tameeni], [SNB], [ALJ].
- `'Lessors'[Source]`: Source system of the lessor. Values: [Leasing].

### 'LessorTypes'

- `'LessorTypes'[Lessor Type]`: Lessor type. Values: [TRIA-ARB], [TRIA-SNB], [ihc], [Tameeni].

### 'InsuranceCompanies'

- `'InsuranceCompanies'[IC]`: Insurance company full name in English. 30 stored values. Look the name up in values/insurance-companies.md.
- `'InsuranceCompanies'[ICShort]`: Insurance company short name. 30 stored values. Look the name up in values/insurance-companies.md. Short codes such as [ART], [AICC], [Der3].

### 'PolicyTypes'

- `'PolicyTypes'[Policy Type]`: Policy type. Values: [New Policy], [Renewal], [Unkown]. Copy the spelling exactly, including [Unkown].

### 'QuotationTypes'

- `'QuotationTypes'[Quotation Type]`: Type of quotation. Values: [New Business], [Renewal], [Unkown]. Copy the spelling exactly, including [Unkown].

### 'Cities'

- `'Cities'[City]`: City name in English. 152 stored values. Look the name up in values/cities.md.
- `'Cities'[Region]`: Region name in English. Values: [Riyadh], [Makkah], [Madinah], [Qasim], [Eastern], [Asir], [Tabouk], [Hail], [Northern Border], [Jizan], [Najran], [Baha], [Al-Jouf]. Riyadh appears to be stored with an invisible trailing space, so a plain "Riyadh" filter can match nothing. Filter it with TREATAS({"Riyadh", "Riyadh" & UNICHAR(160)}, 'Cities'[Region]), which works either way.

### 'RepairMethods'

- `'RepairMethods'[Repair Method]`: Repair method. Values: [Agency], [Non-Agency].

### 'Vehicles'

- `'Vehicles'[Make]`: Vehicle make (brand). 272 stored values. Look the name up in values/vehicle-makes.md. Stored partly in English and partly in Arabic, with several spellings of the same name: use every stored value listed on the line.
- `'Vehicles'[Model]`: Vehicle model. 2501 stored values. Look the name up in values/vehicle-models.md. Stored partly in English and partly in Arabic, with several spellings of the same name: use every stored value listed on the line.
- `'Vehicles'[Make-Model]`: Vehicle make and model combined. Make and model joined by a hyphen, for example [BAIC-X55]. Same mixed spellings as the make and model columns.
- `'Vehicles'[Manufacture Year]`: Vehicle manufacture year.
- `'Vehicles'[Body]`: Vehicle body type. Values: [Seedan], [Small Car 4 Doors], [Truck Less Than 3500 KG], [Open-Air Car 4 Doors], [Sport Car], [Small Car 2 Doors], [Bus Less than 51 seaters], [Motorcycle 2 Wheels], [Truck More Than 3500 KG], [Bus Above 15 Benches], [Public Works Equipment], [Motorcycle 3 Wheels], [Agricultural Heavy Equipment], [Open-Air Car 2 Doors], [Motorcycle 4 Wheels], [Other].
- `'Vehicles'[Color]`: Vehicle colour. Free text entered in Arabic with many spellings of the same colour (345 distinct values). Not reliable as a filter; say so if the user asks for a breakdown by colour.
- `'Vehicles'[Vehicle Purpose]`: Purpose the vehicle is used for. Values: [Private], [Passengers Transport Or Uber/Careem], [Commercial].

### 'Customers'

- `'Customers'[Gender]`: Customer gender. Values: [M], [F], [NA].
- `'Customers'[Marital Status]`: Customer marital status. Values: [Not Married], [Married], [Single], [Separated], [Divorced].
- `'Customers'[Nationality]`: Customer nationality. 180 stored values. Look the name up in values/nationalities.md.
- `'Customers'[Identity Type]`: Customer identity type. Values: [Saudi], [Expat].
- `'Customers'[License Years]`: Years the customer has held a driving licence.
- `'Customers'[Driving Experience (bins)]`: Driving experience in ready-made bands. Each band is labelled by its upper limit, for example [< 5], [< 10], [< 25]. The labels are text, so they sort alphabetically, not by size.

### 'CustomerAgeBins'

- `'CustomerAgeBins'[Customer Age (bins)]`: Customer age in ready-made bands. Works for policies and quotes. Each band is labelled by its upper limit, for example [< 25], [< 30], [< 95]. The labels are text, so they sort alphabetically, not by size.

### 'VehicleAgeBins'

- `'VehicleAgeBins'[Vehicle Age (bins)]`: Vehicle age in ready-made bands. Works for policies and quotes. Values: [< 5], [< 10], [< 15]. Each band is labelled by its upper limit.

### 'SumInsuredBins'

- `'SumInsuredBins'[SumInsured (bins)]`: Sum insured in ready-made bands. Works for policies and quotes. Each band is labelled by its upper limit, for example [< 150K], [< 300K], [< 1000K]. The labels are text, so they sort alphabetically, not by size. K means thousand.

### 'SumInsuredBinsV2'

- `'SumInsuredBinsV2'[SumInsured (bins) V2]`: Sum insured in an alternative set of bands. Values: [<= 50K], [51K to 75K], [76K to 100K], [101K to 150K], [151K to 200K], [201K to 300K], [301K to 500K], [501K to 1M], [> 1M], [Unknown]. Prefer this column for a sum insured breakdown.

### 'DeductibleAmounts'

- `'DeductibleAmounts'[Deductible Amount]`: Deductible amount of the policy or of the request. Values: [1000], [1500], [2000], [2500], [3000], [4000], [5000], [6000], [7000], [7500], [10000].

### 'NCDFreeYears'

- `'NCDFreeYears'[NCD Free Years]`: Number of claim-free years (No Claims Discount). Values: [0], [1], [2], [3], [4], [5], [11], [12], [13], [14], [15].

### 'Features'

- `'Features'[Feature]`: Feature (additional cover) included. 43 stored values. Look the name up in values/leasing-features.md.
- `'Features'[Feature Type]`: Type of feature. Values: [Paid].

### 'Events'

- `'Events'[Policy Status]`: Current status of the policy. Values: [Not Initiated], [Stopped], [Policy Renewed], [Cancelled], [Quotes Generated], [Policy Issued Externally As TPL], [Initiated For Renewal], [Offer Accepted], [Failed], [Issuing Policy], [Offer Selected].
- `'Events'[IsCancelled]`: Boolean. TRUE when the policy was cancelled.
- `'Events'[IsStopped]`: Boolean. TRUE when the contract was stopped.
- `'Events'[IsRenewal]`: Boolean. TRUE when the policy is a renewal.
- `'Events'[Renewal Type]`: Renewal type. Values: [Migrated], [Internal].
- `'Events'[Renewal Action]`: Action taken on the renewal. Values: [Confirm], [Manual Confirmation], [Stop].
- `'Events'[IsPendingToRenewal]`: Boolean. TRUE when the policy is pending renewal.
- `'Events'[IsRenewCancelled]`: Boolean. TRUE when the renewal was cancelled.
- `'Events'[IsNajmUploaded]`: Boolean. TRUE when the policy was uploaded to Najm.
- `'Events'[IsAcknowledged]`: Boolean. TRUE when the policy was acknowledged.
- `'Events'[Tenure Months]`: Lease tenure in months. Values: [12], [24], [36], [48], [60], [72].
- `'Events'[Contract Duration]`: Duration of the lease contract.
- `'Events'[Driving Percentage]`: Driving percentage declared for the driver. A number from 0 to 100 in most records, with a few outliers such as [-100] and [10000].
- `'Events'[Customer Age]`: Customer age in years at the request.
- `'Events'[VehicleAge]`: Vehicle age in years at the request.
- `'Events'[SumInsured]`: Sum insured of the individual policy. Use only for custom brackets; for totals use the measures.
- `'Events'[Policy Issue TAT Minutes (bins)]`: Policy issuance turnaround time in ready-made bands. Very fine bands, 4,234 of them (for example [< 5.00], [< 150.00]). Too granular for a breakdown: use the average, minimum and maximum turnaround measures instead.
- `'Events'[Najm Upload TAT Minutes (bins)]`: Najm upload turnaround time in ready-made bands. Very fine bands, 5,664 of them (for example [< 5.00], [< 150.00]). Too granular for a breakdown: use the average, minimum and maximum turnaround measures instead.
- `'Events'[Shadow Balance Overall (bins)]`: Shadow balance in ready-made bands. Values: [Less than -100,000], [-100,000 to -40,001], [-80,000 to -60,001], [-60,000 to -40,001], [-40,000 to -20,001], [-20,000 to -10,001], [-10,000 to -8,001], [-8,000 to -6,001], [-6,000 to -4,001], [-4,000 to -2,001], [-2,000 to -1], [0], [1 to 2,000], [2,001 to 4,000], [4,001 to 6,000], [6,001 to 8,000], [8,001 to 10,000], [10,001 to 20,000], [20,001 to 40,000], [40,001 to 60,000], [60,001 to 80,000], [80,001 to 100,000], [More than 100,000].
- `'Events'[NCDDiscount]`: No Claims Discount amount. No measure exists: use SUM.
- `'Events'[OtherDiscount]`: Other discount amount. No measure exists: use SUM.
- `'Events'[TotalDiscountWithoutVAT]`: Total discount excluding VAT. No measure exists: use SUM.
- `'Events'[PurchasedDate]`: Date the policy was purchased. Prefer 'Dates' columns for filtering.
- `'Events'[ContractStartDate]`: Lease contract start date.
- `'Events'[ContractEndDate]`: Lease contract end date.
- `'Events'[PolicyExpiryDate]`: Date the policy expires.
- `'Events'[CancelledDate]`: Date the policy was cancelled.

### 'Quotes'

- `'Quotes'[QuotationStatus]`: Status of the quotation. Values: [Initiated], [Accepted], [Purchased].
- `'Quotes'[IsPurchased]`: Boolean. TRUE when the quote was purchased.
- `'Quotes'[IsAcceptedQuote]`: Boolean. TRUE when the quote was accepted.
- `'Quotes'[IsActiveQuote]`: Boolean. TRUE when the quote is still active.
- `'Quotes'[IsValidResponse]`: Boolean. TRUE when the insurance company returned a valid quote.
- `'Quotes'[IsLateResponse]`: Boolean. TRUE when the insurance company responded late.
- `'Quotes'[Competition]`: Competitive position of the quote against the other quotes of the same request. Values: [No Quotation], [Competitive], [Not Competitive].
- `'Quotes'[Difference To Winning  Category]`: Price gap between the quote and the winning quote, in bands. Values: [Best Offer], [0% to 5%], [5% to 10%], [10% to 20%], [More than 20%], [Late Quotation], [No Quotation]. The column name has two spaces between Winning and Category.
- `'Quotes'[Accepted Deductible Amount]`: Deductible option that was accepted. Values: [0], [1000], [1500], [2000], [2500], [3000], [4000], [5000], [6000], [7000], [7500], [10000].

### 'QuoteDeductibles'

- `'QuoteDeductibles'[DeductibleAmount]`: Deductible option of the quoted price. Values: [500], [1000], [1500], [2000], [2500], [3000], [3500], [4000], [4500], [5000], [5500], [6000], [6500], [7000], [7500], [10000], [20000], [25000], [35000], [50000].
- `'QuoteDeductibles'[Competition]`: Competitive position of the price for that deductible option. Values: [Not Competitive], [Competitive], [Other].
- `'QuoteDeductibles'[DifferenceToWinningCategory]`: Price gap to the winning price for that deductible option, in bands. Values: [Best Offer], [0% to 5%], [5% to 10%], [10% to 20%], [More than 20%], [Other].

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

## Derived metrics

Metrics users ask for that have no measure in the model. These are proposed formulas. Present them as proposals, as SKILL.md describes: say there is no official measure, show the formula used, and offer the alternatives.

### Conversion rate

No single measure exists. Proposed formulas, not confirmed by the BI team.

Building blocks: [# Queries] (requests, by created date), [# Policies per Created Date], [# Policies], [# Quotes - Accepted], [Quotes - Accepted Success Rate %] (existing measure).

| Formula | Calculation | Meaning |
|---|---|---|
| Request to policy | [# Policies per Created Date] divided by [# Queries] | Of the requests created in the period, how many became policies. Both sides on the created date. |
| Accepted quote to policy | [Quotes - Accepted Success Rate %] | Existing measure: policies over accepted quotes. |

All variants in one query:

```dax
EVALUATE
ROW(
    "Requests", [# Queries],
    "Policies by created date", [# Policies per Created Date],
    "Request to policy", DIVIDE([# Policies per Created Date], [# Queries]),
    "Accepted quote to policy", [Quotes - Accepted Success Rate %]
)
```

Do not divide [# Policies] by [# Queries] over a period: the first follows the purchase date and the second the created date.

### Cancellation rate

No measure exists. Proposed formulas.

Building blocks: [# Policies], [# Policies - Cancelled], [# Policies - Cancelled per Cancelled Date].

| Formula | Calculation | Meaning |
|---|---|---|
| Cancelled share of policies sold | [# Policies - Cancelled] divided by [# Policies] | Of the policies purchased in the period, how many were later cancelled. |
| Cancellations in the period over sales in the period | [# Policies - Cancelled per Cancelled Date] divided by [# Policies] | Cancellations that happened in the period, against sales in the same period. |

All variants in one query:

```dax
EVALUATE
ROW(
    "Policies", [# Policies],
    "Cancelled, by purchase date", [# Policies - Cancelled],
    "Cancelled share of policies sold", DIVIDE([# Policies - Cancelled], [# Policies]),
    "Cancelled, by cancellation date", [# Policies - Cancelled per Cancelled Date],
    "Cancellations over sales in the period", DIVIDE([# Policies - Cancelled per Cancelled Date], [# Policies])
)
```
