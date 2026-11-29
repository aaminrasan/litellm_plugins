# Motor semantic layer

Model: `Motor_Model`. DAX tool: `pbi_mcp-dax_query_operations`.

Use only the tables, columns and measures listed here. Copy every name character by character, including spaces, symbols and spelling as written.

## Contents

- [Model rules](#model-rules)
- [Tables](#tables)
- [Columns](#columns)
- [Measures](#measures)
- [Examples](#examples)

## Model rules

- [GWP] is VAT excluded and is the default when the user says GWP. Use [Total Policy Cost] for GWP with VAT.
- 'Dates' follows the purchase date. For questions about policies expiring in a period filter 'PolicyExpiryDates' instead.
- [# Renewals] counts new sales that are renewals. [# Renewed Policies] and the 'Renewed ... %' measures are retention figures on the expiring policies.
- Quote, campaign and notification measures can be broken down by date only (quotes also by insurance type).

## Tables

- 'DAX Measures': Holds the pre calculated measures. They are metrics, not columns: use them only as name/expression pairs, never in group by or filters.
- 'Policies': Fact table, one row per purchased policy.
- 'Dates': Calendar by policy PURCHASE date. Default date table for every measure.
- 'PolicyExpiryDates': Calendar by policy EXPIRY date. Use it instead of 'Dates' when the user asks about policies expiring in a period.
- 'Customer': Customer attributes (gender, age, nationality, education).
- 'Vehicle', 'Make', 'Model', 'Body', 'Color', 'VehiclePurpose': Vehicle attributes.
- 'InsuranceCompany': Insurance company of the policy. 'InsuranceCompanyOld' = previous policy's company, 'InsuranceCompanyNew' = company the policy was renewed with, 'Insurance CompanyReturned' = company of the returned customer's earlier policy.
- 'Payment Type': Payment methods and gateways.
- 'City': City and region of the customer.
- 'TAMEENI_EVNT_PRCHSD_ADDON': Add-ons purchased with policies.
- 'FinancialTarget': Financial targets, used with the target measures.
- 'UniqueQuotesSummary', 'ConversionRate': Pre-aggregated quote tables. They are related to 'Dates' only, so quote figures cannot be split by make, city, insurance company or customer attributes.

## Columns

Reference a column as `'Table'[Column]`.


### 'Dates'

- `'Dates'[Date]`: Purchase date at day grain. Use for a specific day, a date range, or time intelligence such as SAMEPERIODLASTYEAR('Dates'[Date]).
- `'Dates'[Year]`: 4-digit calendar year of purchase (e.g. 2026).
- `'Dates'[Quarter]`: Quarter of purchase. Values: [Q1], [Q2], [Q3], [Q4].
- `'Dates'[MonthNo]`: Month number of purchase (1-12).
- `'Dates'[Month]`: Full month name.
- `'Dates'[MonthShort]`: 3-letter month name (e.g. 'Jan', 'Feb').
- `'Dates'[Year-Month]`: Year and month label, useful for monthly trends across years.
- `'Dates'[Week]`: Week of the year label (e.g. 'W11').
- `'Dates'[DayNo]`: Day of the month (1-31).
- `'Dates'[Day]`: Name of the day of the week.
- `'Dates'[WeekDay]`: Day of the week number (1-7).

### 'PolicyExpiryDates'

- `'PolicyExpiryDates'[Date]`: Policy expiry date at day grain.
- `'PolicyExpiryDates'[Year]`: Year the policy expires.
- `'PolicyExpiryDates'[Quarter]`: Quarter the policy expires. Values: [Q1], [Q2], [Q3], [Q4].
- `'PolicyExpiryDates'[MonthNo]`: Month number the policy expires (1-12).
- `'PolicyExpiryDates'[MonthShort]`: 3-letter month the policy expires.

### 'Policies'

- `'Policies'[Purchase Date]`: Date the policy was purchased. Prefer 'Dates' columns for filtering.
- `'Policies'[Policy Effective Date]`: Date the insurance cover starts.
- `'Policies'[Policy Expiry Date]`: Date the insurance cover ends. Prefer 'PolicyExpiryDates' columns for filtering.
- `'Policies'[EventType]`: Known as Insurance Type or Insurance Category Values: [TPL] (Third Party Liability / Basic), [COMP] (Comprehensive / Full Coverage).
- `'Policies'[InsuranceType]`: Known as Financial Insurance Product. Values: [3-Party] (Basic TPL), [SANAD Plus] (Enhanced TPL), [Comprehensive] (Full motor cover), [WafiSmart] (Telematics-based), [ARTCOMP] (Specialist Comprehensive), [Own Damage] (OD only coverage).
- `'Policies'[InsuranceTypeDetails]`: More detailed insurance product name than InsuranceType.
- `'Policies'[PurchaseType]`: Business segment. Values: [Renewal] (Standard), [New Business] (First acquisition), [Returned] (Customer came back after a long gap).
- `'Policies'[Insurance Purpose]`: Reason for insurance. Values: [New Insurance] (Standard buy), [Ownership Transfer] (Buying/Selling used car).
- `'Policies'[InspectionType]`: Vehicle verification method. Values: [No Inspection], [LivePhoto], [NoPhoto], [GeneralPhoto], [PhysicalPhoto].
- `'Policies'[Device]`: Platform source. Values: [1] (Web / Desktop browser), [2] (Mobile App / Mobile Web).
- `'Policies'[Elligible For Renewal]`: Boolean. TRUE when the policy is eligible for renewal.
- `'Policies'[LateRenewal]`: Integer flag. [1] renewed late (more than 30 days after expiry), [0] renewed on time.
- `'Policies'[SameICRenewed]`: Integer flag. [1] renewed with the same insurance company, [0] renewed with a different one.
- `'Policies'[NEW_CST_FLG]`: Boolean. TRUE = first-time customer on the platform, FALSE = existing customer.
- `'Policies'[NEW_VHCL_FLG]`: Boolean. TRUE = vehicle insured on the platform for the first time, FALSE = vehicle seen before.
- `'Policies'[NewInsuranceType]`: Insurance type of the policy this one was renewed into.
- `'Policies'[OldInsuranceType]`: Insurance type of the previous policy that this one renews.
- `'Policies'[ReturnedInsuranceType]`: Insurance type of the returned customer's earlier policy.
- `'Policies'[OldGapPeriod]`: Gap between the previous policy and this purchase.
- `'Policies'[Old Gap Period (bins)]`: Gap period grouped into ready-made bands.
- `'Policies'[Policy Amount]`: Amount of the individual policy. Use only to build custom price brackets; for totals use the measures.
- `'Policies'[Policy Amount (Bins)]`: Policy amount grouped into ready-made price bands.
- `'Policies'[Deductible Amount]`: Deductible, also called excess: the amount the customer pays on a claim.
- `'Policies'[NCD]`: No Claims Discount level of the policy.
- `'Policies'[SumInsured]`: Sum insured: the estimated value of the vehicle.
- `'Policies'[SumInsured (bins)]`: Sum insured grouped into ready-made bands.
- `'Policies'[VehicleAge]`: Vehicle age in years at purchase. Stored as text: wrap in VALUE() for maths.
- `'Policies'[Vehicle Age (bins)]`: Vehicle age grouped into ready-made bands.
- `'Policies'[CustomerAge]`: Customer age in years at purchase. Stored as text: wrap in VALUE() for maths.
- `'Policies'[IsLuxuryCar]`: Boolean. TRUE for luxury vehicles.
- `'Policies'[Is Contain Addon]`: Boolean. TRUE when the policy was bought with at least one add-on.
- `'Policies'[Have SurPlus]`: Boolean. TRUE when the policy has an insurance surplus.
- `'Policies'[HaveMidSubscription]`: Boolean. TRUE when the customer has a MID subscription.
- `'Policies'[IS_Agent]`: Integer flag. [1] policy sold through an agent.
- `'Policies'[FirstCampaign]`: Marketing attribution, first touch: campaign.
- `'Policies'[FirstMedium]`: Marketing attribution, first touch: medium.
- `'Policies'[FirstSource]`: Marketing attribution, first touch: source.
- `'Policies'[LastCampaign]`: Marketing attribution, last touch: campaign.
- `'Policies'[LastMedium]`: Marketing attribution, last touch: medium.
- `'Policies'[LastSource]`: Marketing attribution, last touch: source.
- `'Policies'[AIRecommendationMode]`: AI recommendation mode applied to the purchase.
- `'Policies'[IsAIRecommendationQuoteDisplayed]`: Integer flag. [1] an AI recommended quote was displayed.
- `'Policies'[IsAIRecommendationQuoteSelected]`: Integer flag. [1] the AI recommended quote was selected.
- `'Policies'[IsAIRecommendationQuotePurchased]`: Integer flag. [1] the AI recommended quote was purchased.
- `'Policies'[IsAIUpsellingQuoteDisplayed]`: Integer flag. [1] an AI upselling quote was displayed.
- `'Policies'[IsAIUpsellingQuoteSelected]`: Integer flag. [1] the AI upselling quote was selected.
- `'Policies'[IsAIUpsellingQuotePurchased]`: Integer flag. [1] the AI upselling quote was purchased.

### 'Customer'

- `'Customer'[Gender]`: Customer gender.
- `'Customer'[Age]`: Customer age in years (number).
- `'Customer'[Customer Age (bins)]`: Customer age in ready-made 5-year bands.
- `'Customer'[Customer Age (Bins) - Custom]`: Customer age in business bands (e.g. 'Up to 21', '22-24').
- `'Customer'[Nationality]`: Customer nationality.
- `'Customer'[Education]`: Customer education level.
- `'Customer'[Identity Type]`: Customer identity document type.
- `'Customer'[# Policies Per Customer]`: Number of policies the customer has bought. Use to group customers by purchase frequency.
- `'Customer'[# Vehicles Per Customer]`: Number of distinct vehicles the customer has insured.

### 'SocialStatus'

- `'SocialStatus'[Social Status]`: Customer marital / social status.

### 'Occupation'

- `'Occupation'[Occupation]`: Customer occupation.

### 'Vehicle'

- `'Vehicle'[Manufacure Year]`: Vehicle manufacture year (model year).
- `'Vehicle'[Registartion Type]`: Vehicle registration type.
- `'Vehicle'[# Policies Per Vehicle]`: Number of policies bought for the vehicle.

### 'Make'

- `'Make'[MakeUnified]`: Vehicle make, also called brand or manufacturer (e.g. 'Toyota', 'Hyundai').

### 'Model'

- `'Model'[Unified Model]`: Vehicle model (e.g. 'Camry', 'Elantra').

### 'Body'

- `'Body'[Body]`: Vehicle body type.

### 'Color'

- `'Color'[Color]`: Vehicle colour.

### 'VehiclePurpose'

- `'VehiclePurpose'[Vehicle Purpose]`: Purpose the vehicle is used for.

### 'RepairMethod'

- `'RepairMethod'[Repair Method]`: Repair method of the policy (agency or workshop).

### 'InsuranceCompany'

- `'InsuranceCompany'[Insurance Company]`: Full English name of the Insurance Provider. Values: [Alahlia For Cooperative Insurance Co.], [GULF Union Al-Ahlia cooperative insurance Company], [Malath Cooperative Insurance Co], [Arabia Insurance Cooperative Company], [Wala’a Cooperative Insurance Co.], [Arabian Shield Insurance], [Allied Cooperative Insurance Group], [Dummy API], [Salama], [Mutakamela Insurance Company], [Gulf General Cooperative Insurance Company], [Al Etihad Cooperative Insurance Co.], [Aljazira Takaful Ta’awuni Company], [Wataniya Insurance Company], [The Mediterranean & Gulf Cooperative Insurance & reinsurance Co.(S.J.S.C)], [United Cooperative Assurance Co.], [Saudi Arabian Cooperative Insurance Co], [Tawuniya Cooperative Insurance Company], [Tawuniya Cooperative - Sanad Plus], [Al Rajhi Takaful Insurance Company], [Al Sagr Insurance Company], [Alinma tokio Marine company], [Amana cooperative insurance], [Gulf Insurance Group], [Liva Insurance Company], [Tawuniya Flex Cooperative Insurance Company], [Orient Insurance Company], [Buruj Cooperative Insurance Company], [Tree Digital Insurance Agency by Tawuniya], [Amana Cooperative Insurance Company], [Malath Insurance], [Tawuniya Cooperative], [Allied Cooperative Insurance Group (ACIG)], [Gulf General Insurance], [ALETIHAD Cooperative Insurance Company], [Tawuniya Cooperative Insurance]
- `'InsuranceCompany'[IC Short Name]`: Abbreviated provider name. Values: [AlAhlia], [GulfUnion], [Malath], [AICC], [walaa], [Der3], [ACIG], [DMI], [Salama], [mutakamela], [GGCIC], [TUCI], [AJT], [WIC], [Medgulf], [UCA], [SAICO], [Tawuniya], [TawuniyaSanadPlus], [ART], [AlSagr], [ATMC], [ACI], [GIG], [Liva], [TawuniyaFlex], [Orient], [Arabian Shield Insurance], [Buruj], [Tree], [Wala’a Cooperative Insurance Co.], [Amana Cooperative Insurance Company], [GGI], [ALETIHAD], [Al Sagr]

### 'InsuranceCompanyOld'

- `'InsuranceCompanyOld'[Old IC Short Name]`: Short name of the insurance company of the previous policy. Same values as IC Short Name.

### 'InsuranceCompanyNew'

- `'InsuranceCompanyNew'[New IC Short Name]`: Short name of the insurance company the policy was renewed with. Same values as IC Short Name.

### 'Insurance CompanyReturned'

- `'Insurance CompanyReturned'[Returned IC Short Name]`: Short name of the insurance company of the returned customer's earlier policy.

### 'Payment Type'

- `'Payment Type'[Payment Type]`: Specific transaction method. Values: [SADAD] (Direct bill payment via bank), [MasterCard] (Standard credit/debit), [VISA] (Standard credit/debit), [Wallet] (Tameeni internal balance), [Tameeni Recharge] (Balance top-up), [SADAD Biller] (SADAD via banking application), [HYPERPAY_MADA] (Mada card via HyperPay), [HYPERPAY_MASTER] (Mastercard via HyperPay), [HYPERPAY_VISA] (Visa via HyperPay), [Mastercard_Installment] (Credit card split payment), [VISA_Installment] (Credit card split payment), [SADADDirectBiller] (Direct bank integration), [MADA_PAYFORT] (Mada card via Payfort/Amazon), [Checkout_Master] (Mastercard via Checkout.com), [Checkout_Visa] (Visa via Checkout.com), [Checkout_MADA] (Mada via Checkout.com), [AlRajhi_MasterCard] (Mastercard via AlRajhi Bank), [AlRajhi_VISA] (Visa via AlRajhi Bank), [AlRajhi_MADA] (Mada via AlRajhi Bank), [Tabby_Installment] (Tabby Buy Now Pay Later standard), [SadadEdaat] (Edaat platform payment), [UNKNOW] (Unclassified or missing payment method), [Tamara_Installment] (Tamara Buy Now Pay Later standard), [TAP_MADA] (Mada via Tap gateway), [TAP_MASTER] (Mastercard via Tap gateway), [TAP_VISA] (Visa via Tap gateway), [Tamara_Installment_Split_By_Six] (Tamara 6-month installment plan), [TabbySplitByFour] (Tabby 4-month installment plan), [TabbySplitBySix] (Tabby 6-month installment plan), [TabbySplitByEight] (Tabby 8-month installment plan), [TabbySplitByTwelve] (Tabby 12-month installment plan), [TamaraSplitByNine] (Tamara 9-month installment plan).
- `'Payment Type'[Payment Gateway]`: the payment gateway that made the payment Values: [Payfort] (Amazon), [SADAD], [HyperPay], [Checkout], [AlRajhi], [Tabby], [Tamara], [Tap]

### 'City'

- `'City'[City]`: City name in English.
- `'City'[Region]`: Region name in English.

### 'DeviceTypeMaster'

- `'DeviceTypeMaster'[DeviceType]`: Name of the device or platform the policy was bought from.

### 'NewApp'

- `'NewApp'[NewApp]`: Whether the purchase came from the new app.

### 'Bundle'

- `'Bundle'[Bundle]`: Bundle / quote type of the purchase.

### 'FlowTypes'

- `'FlowTypes'[Flow Type]`: Purchase flow type.

### 'MIDSubscriptionStatus'

- `'MIDSubscriptionStatus'[MID Subscription Status]`: Status of the customer's MID subscription.

### 'TAMEENI_EVNT_PRCHSD_ADDON'

- `'TAMEENI_EVNT_PRCHSD_ADDON'[AddonName]`: Specific extra feature. Values: [OD] (Own Damage), [Hero], [Flex], [Vas], [MBI].
- `'TAMEENI_EVNT_PRCHSD_ADDON'[AddOnAmount]`: Price paid for the add-on. No measure exists: use SUM.
- `'TAMEENI_EVNT_PRCHSD_ADDON'[TameeniCommission]`: Commission earned on the add-on, VAT included. No measure exists: use SUM for total add-on commission.
- `'TAMEENI_EVNT_PRCHSD_ADDON'[Referral]`: Referral amount on the add-on. No measure exists: use SUM.
- `'TAMEENI_EVNT_PRCHSD_ADDON'[PRCHSD_CRT_DT]`: Purchase date of the add-on.

### 'FinancialTarget'

- `'FinancialTarget'[Company]`: Company the target belongs to.
- `'FinancialTarget'[Product]`: Product the target belongs to.
- `'FinancialTarget'[SubProduct]`: Sub-product of the target.
- `'FinancialTarget'[Measure]`: Which measure the target is set for.
- `'FinancialTarget'[Insurance Type]`: Insurance type of the target.
- `'FinancialTarget'[Revenue Type]`: Revenue type of the target.

### 'UniqueQuotesSummary'

- `'UniqueQuotesSummary'[InsuranceType]`: Insurance type of the quotes. The only breakdown available for quote measures besides date.
- `'UniqueQuotesSummary'[TotalCancelledPolicies]`: Cancelled policies per day. No measure exists: use SUM. Breakdown by date and insurance type only.
- `'UniqueQuotesSummary'[TotalRefundedAmount]`: Refunded amount per day. No measure exists: use SUM. Breakdown by date and insurance type only.

### 'ConversionRate'

- `'ConversionRate'[InsuranceType]`: Insurance type in the monthly conversion table.
- `'ConversionRate'[PurchaseType]`: Purchase type in the monthly conversion table.
- `'ConversionRate'[Purchases]`: Monthly purchases. For conversion rate use DIVIDE(SUM('ConversionRate'[Purchases]), SUM('ConversionRate'[TotalUniqueQuotes])).
- `'ConversionRate'[TotalUniqueQuotes]`: Monthly unique quotes, the denominator of the conversion rate.

## Measures

All measures live in `'DAX Measures'`. Reference a measure as `[Measure name]`, and only as a name/expression pair, never as a group-by column or filter.

- `[# Policies]`: Policy count, also called policies sold or sales volume. Number of policies purchased.
- `[# New Business]`: Policies sold as new business: no previous policy and not a returning customer.
- `[# Renewals]`: Policies sold that renew a previous policy. This is the sales view of renewals, counted on the purchase date of the new policy.
- `[# Returned]`: Policies sold to returned customers: customers who came back after a gap without renewing.
- `[# Renewed Policies]`: Eligible policies that were renewed on time. Excludes late renewals (more than 30 days after expiry). This is the retention view, counted on the original policy.
- `[# Eligible For Renewal]`: Policies eligible for renewal. Base of all retention rates.
- `[# Policies YTD]`: Policy count year to date.
- `[# New Business YTD]`: New business policy count year to date.
- `[# Renewals YTD]`: Renewal policy count year to date.
- `[# Returned YTD]`: Returned policy count year to date.
- `[# New Clients]`: Policies sold to first-time customers. Counts policies, not customers.
- `[# New Vehicles]`: Policies sold for vehicles insured on the platform for the first time.
- `[# Existing Clients With New Vehicle]`: Policies sold to existing customers for a vehicle new to the platform.
- `[# Existing Clients]`: Policies sold to existing customers. Counts policies, not customers.
- `[# Existing Vehicles]`: Policies sold for vehicles already seen on the platform.
- `[# Late Renewed Policies]`: Policies renewed late, more than 30 days after their expiry date.
- `[Actual Paid Amount]`: Net amount actually paid by customers after discounts.
- `[Total Policy Cost]`: GWP VAT included. Total cost of policies including VAT. Use when the user asks for GWP with VAT.
- `[Payment Service Cost]`: Payment service (installment) cost charged on policies.
- `[Tabby Commission]`: Commission due to Tabby.
- `[Actual Paid Tabby Commission]`: Tabby commission actually paid.
- `[# Renewed Target]`: Renewal target: 65% of the policies eligible for renewal.
- `[# Renewed Diff Target vs. Actual]`: Gap between the renewal target and policies renewed on time. Never below zero.
- `[# Renewed Diff Eligible vs. Actual]`: Eligible policies not renewed on time. Never below zero.
- `[# Renewed Policies (Include Late Renewal)]`: Policies that were renewed, on time or late.
- `[# Renewed The Same IC]`: Policies renewed on time with the same insurance company.
- `[# Renewed The Same IC (Iclude Late Renewal)]`: Policies renewed with the same insurance company, on time or late.
- `[GWP Growth %]`: GWP growth, also called sales growth: change in GWP versus the same period last year. Ratio: show as a percentage.
- `[Commission Growth %]`: Change in commission versus the same period last year. Ratio: show as a percentage.
- `[Target Amount]`: Financial target amount. Break down with 'FinancialTarget' columns or by date.
- `[Referrals]`: Referral income.
- `[Tamarah Income]`: Income from the Tamara payment service (same amount as Payment Service Cost).
- `[Revenue]`: Total revenue, also called total earnings: Referrals + Tamarah Income + Commission.
- `[Target Achievement %]`: Performance against target: revenue divided by target amount. Ratio: show as a percentage.
- `[Target vs. Actual Diff Amount]`: Target amount minus revenue (amount still remaining to reach the target).
- `[Target vs. Actual Diff %]`: Share of the target still remaining. Ratio: show as a percentage.
- `[Revenue Growth %]`: Change in revenue versus the same period last year. Ratio: show as a percentage.
- `[# Unique Customers]`: Distinct number of customers who purchased.
- `[# Unique Vehicles]`: Distinct number of vehicles insured.
- `[# Active Policies]`: Policies in force today: effective date on or before today and expiry date on or after today.
- `[# Unique Customers As Of Last Year]`: Distinct customers who purchased before 1 January of the current year.
- `[# Unique Vehicles As Of Last Year]`: Distinct vehicles insured before 1 January of the current year.
- `[# New Customers Current Year]`: Customers added this year: unique customers minus unique customers as of last year.
- `[# New Vehicles Current Year]`: Vehicles added this year: unique vehicles minus unique vehicles as of last year.
- `[GWP]`: Gross Written Premium, also called premium. VAT excluded. Use this when the user says GWP without mentioning VAT.
- `[GWP New Business]`: Gross Written Premium (VAT excluded) from new business policies.
- `[GWP Renewal]`: Gross Written Premium (VAT excluded) from renewal policies.
- `[GWP Returned]`: Gross Written Premium (VAT excluded) from returned policies.
- `[Renewals %]`: Share of renewal policies out of all policies sold. Ratio: show as a percentage.
- `[Returned %]`: Share of returned policies out of all policies sold. Ratio: show as a percentage.
- `[New Business %]`: Share of new business policies out of all policies sold. Ratio: show as a percentage.
- `[Eligible %]`: Share of policies that are eligible for renewal. Ratio: show as a percentage.
- `[Goal Achievment %]`: Renewal goal achievement: policies renewed on time divided by the renewal target. Ratio: show as a percentage.
- `[Loss Policies %]`: Lost or churn rate: eligible policies not renewed on time divided by eligible policies. Ratio: show as a percentage.
- `[Payment Service Vat]`: VAT on the payment service cost.
- `[Debit Amount]`: Debit amount on policies.
- `[Earned Points Value]`: Value of loyalty points earned.
- `[Najm Accident Inquiry Fees]`: Najm accident inquiry fees.
- `[Najm NCD Inquiry Fees]`: Najm no-claims-discount (NCD) inquiry fees.
- `[Yakeen Fees]`: Yakeen identity verification fees.
- `[Saudi Post Fees]`: Saudi Post address fees.
- `[HyperPay Commission]`: Commission due to HyperPay.
- `[Actual Paid HyperPay Commission]`: HyperPay commission actually paid.
- `[Commission]`: Commission earned on policies (IHC commission), VAT included. Subtract [Commission Vat] for VAT excluded. Does not include add-on commission.
- `[Commission Vat]`: VAT part of the commission.
- `[SadadEdaat Commission]`: Commission due to SADAD / Edaat.
- `[Actual Paid SadadEdaat Commission]`: SADAD / Edaat commission actually paid.
- `[Fees_]`: Total fees amount on policies.
- `[Coupon Value]`: Total value of coupons (discount codes) used.
- `[Due To IC]`: Amount due to insurance companies (settlement).
- `[Watheq Fees]`: Watheq fees.
- `[Payment Gateway Fees]`: Payment gateway fees.
- `[Nabaa Fees]`: Nabaa fees.
- `[Tahaqaq Fees]`: Tahaqaq fees.
- `[Renewed Policies % (From Eligible)]`: Renewal rate, also called retention rate: policies renewed on time divided by eligible policies. Ratio: show as a percentage.
- `[Tawuniyah Renewal Rate %]`: Offline renewal campaign: share of renewed policies that renewed with Tawuniya. Ratio: show as a percentage.
- `[Renewed The Same IC %]`: Share of eligible policies renewed on time with the same insurance company. Ratio: show as a percentage.
- `[Renewed The Same IC % (Include Late Renewal)]`: Share of eligible policies renewed with the same insurance company, on time or late. Ratio: show as a percentage.
- `[Renewed Policies % (Include Late From Eligible)]`: Renewal rate including late renewals, divided by eligible policies. Ratio: show as a percentage.
- `[Policies Growth %]`: Change in policy count versus the same period last year. Ratio: show as a percentage.
- `[Customers Growth %]`: Customer base growth: new customers this year divided by unique customers as of last year. Ratio: show as a percentage.
- `[Vehicles Growth %]`: Vehicle base growth: new vehicles this year divided by unique vehicles as of last year. Ratio: show as a percentage.
- `[# Clicked Notifications]`: Renewal notifications that were clicked.
- `[# Salary Time Notifications]`: Renewal notifications sent at salary time.
- `[# Success Notifications]`: Renewal notifications delivered successfully.
- `[# Targeted 1 Day After]`: Customers targeted 1 day after expiry.
- `[# Targeted 15 Days]`: Customers targeted 15 days before expiry.
- `[# Targeted 3 Days]`: Customers targeted 3 days before expiry.
- `[# Targeted 30 Days]`: Customers targeted 30 days before expiry.
- `[# Targeted 44 Days]`: Customers targeted 44 days before expiry.
- `[# Targeted 7 Days After]`: Customers targeted 7 days after expiry.
- `[# Total Notifications]`: Renewal WhatsApp/SMS notifications: total sent. Notification measures can be broken down only by date.
- `[# Whatsapp Three Days]`: WhatsApp notifications sent 3 days before expiry.
- `[Cliked From Success %]`: Click rate: clicked notifications divided by successful notifications. Ratio: show as a percentage.
- `[# Created]`: Offline renewal campaign: records created. Campaign measures can be broken down only by date.
- `[# Application Created]`: Offline renewal campaign: applications created.
- `[# Application Creation Fail]`: Offline renewal campaign: applications that failed to be created.
- `[# No Quote Retrieved]`: Offline renewal campaign: cases where no quote was retrieved.
- `[# Normal Purchase After Notifing]`: Offline renewal campaign: normal purchases made after the notification.
- `[# Notification Sent]`: Offline renewal campaign: notifications sent.
- `[# Policy Renewed]`: Offline renewal campaign: policies renewed.
- `[# Purchase Using Offline Quote]`: Offline renewal campaign: purchases made using the offline quote.
- `[# Renewed Before Notifing]`: Offline renewal campaign: policies renewed before the notification was sent.
- `[# Renewed With Tawuniyah]`: Offline renewal campaign: policies renewed with Tawuniya.
- `[# Renewed Different IC]`: Policies renewed on time with a different insurance company (switched insurer).
- `[Renewed Different IC %]`: Share of eligible policies renewed on time with a different insurance company. Ratio: show as a percentage.
- `[Wallet Discount]`: Total discount paid from the Tameeni wallet.
- `[Qitaf Earn Fees]`: Qitaf points earning fees.
- `[Actual Amount Transferred To IC]`: Amount actually transferred to insurance companies.
- `[Actual Amount Transferred To IHC]`: Amount actually transferred to IHC.
- `[# Active Customers]`: Distinct customers with a policy in force today.
- `[# Active Existing Customers]`: Active customers who were existing customers at purchase.
- `[# Active New Customers]`: Active customers who were first-time customers at purchase.
- `[# New Customers]`: Distinct first-time customers.
- `[# Existing Customers]`: Distinct existing (repeat) customers.
- `[# Existing Returned Customers]`: Distinct existing customers whose purchase was not a renewal of a previous policy.
- `[# Existing Renewal Customers]`: Distinct customers who purchased a renewal.
- `[Features Taxable Amount]`: Taxable amount of paid features on policies.
- `[# Policies With Paid Features]`: Policies that include at least one paid feature (features taxable amount above zero).
- `[# Unique Quotes - based on day]`: Unique quotes counted per day. Can be broken down only by date and 'UniqueQuotesSummary'[InsuranceType].
- `[# Unique Quotes - based on Month]`: Unique quotes counted per month. Can be broken down only by date, 'ConversionRate'[InsuranceType] and 'ConversionRate'[PurchaseType].
- `[# Quotes]`: Total number of quotes generated. Can be broken down only by date and 'UniqueQuotesSummary'[InsuranceType].
- `[# Policies (PY)]`: Policy count for the same period one year earlier (previous year).
- `[GWP (PY)]`: Gross Written Premium (VAT excluded) for the same period one year earlier.
- `[Surplus]`: Insurance surplus amount.
- `[Extra Commission]`: Extra commission amount on top of the standard commission.

## Examples

**Total GWP VAT included**

```dax
EVALUATE SUMMARIZECOLUMNS( "GWP VAT Included", [Total Policy Cost] )
```

**Number of policies by customer age**

```dax
EVALUATE SUMMARIZECOLUMNS( 'Policies'[CustomerAge], "Number of Policies", [# Policies] )
```

**Top 5 vehicle makes by GWP for comprehensive policies in 2026**

```dax
EVALUATE TOPN( 5, SUMMARIZECOLUMNS( 'Make'[MakeUnified], TREATAS( {2026}, 'Dates'[Year] ), TREATAS( {"COMP"}, 'Policies'[EventType] ), "Gross Written Premium", [GWP] ), [Gross Written Premium], DESC ) ORDER BY [Gross Written Premium] DESC
```

**Number of policies and revenue by insurance company for luxury cars**

```dax
EVALUATE SUMMARIZECOLUMNS( 'InsuranceCompany'[IC Short Name], TREATAS( {TRUE}, 'Policies'[IsLuxuryCar] ), "Number of Policies", [# Policies], "Revenue", [Revenue] )
```

**GWP by payment gateway in Riyadh region for Q1 2026**

```dax
EVALUATE SUMMARIZECOLUMNS( 'Payment Type'[Payment Gateway], TREATAS( {2026}, 'Dates'[Year] ), TREATAS( {"Q1"}, 'Dates'[Quarter] ), TREATAS( {"Riyadh"}, 'City'[Region] ), "Gross Written Premium", [GWP] )
```
