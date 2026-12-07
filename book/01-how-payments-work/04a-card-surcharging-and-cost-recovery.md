# 4A. Card surcharging: recovering acceptance costs without breaking checkout

**Part I — Understanding Payments** · Prerequisites: Chapters 3–4 · **Editorial draft, 7 December 2026; specialist review pending**

## Learning outcomes

Distinguish cost recovery from cost reduction; evaluate whether surcharging is commercially worthwhile and permitted; specify an omnichannel integration with a PSP; and reconcile the surcharge from shopper consent to settlement, refund and dispute.

## 4A.1 What is the merchant trying to achieve?

A card surcharge is an additional amount charged because the shopper uses an eligible card. It transfers some acceptance costs to the shopper; it does not make interchange, scheme fees or acquiring fees disappear. In fact, percentage-based processing fees may also apply to the surcharge itself.

A convenience fee, service fee, cash discount and surcharge are not interchangeable labels. Their legal and scheme definitions and permitted use differ. Renaming a prohibited surcharge is not a workaround. Ask legal and the acquirer before designing any such fee.

Consider alternatives first: renegotiate PSP pricing, use local acquiring where appropriate, optimize eligible network routing, improve payment mix or reduce avoidable retries and operational costs. Compare the impact on paid-order contribution rather than MDR in isolation. See [Chapter 4](04-payment-fees-interchange-and-mdr.md) and [Chapter 6](../02-payment-products-and-infrastructure/06-payment-gateways-routing-and-orchestration.md).

## 4A.2 Decide whether the economics work

Hypothetical US merchant; all amounts USD. Assume 10,000 otherwise successful $100 purchases on eligible credit cards per month, 2.5% percentage-only processing fee on the full captured amount, a permissible 2% surcharge and $25 contribution per otherwise successful order **after baseline payment fees**. Assume 2% of these orders are lost after the change and no payment-method switching, refunds or other incremental costs.

| Item | Calculation | Monthly amount |
| --- | --- | ---: |
| Baseline contribution | 10,000 × $25 | $250,000 |
| Orders retained | 10,000 × 98% | 9,800 |
| Gross surcharge collected | 9,800 × $2 | $19,600 |
| Additional processing fee on surcharge | $19,600 × 2.5% | $490 |
| Net surcharge recovery | $19,600 − $490 | $19,110 |
| Lost order contribution | 200 × $25 | $5,000 |
| Incremental contribution | $19,110 − $5,000 | **$14,110** |

The break-even loss fraction in this simplified example is $1.95 / ($25 + $1.95), or approximately 7.24%. This is not a conversion prediction or recommended rate. In a real model, include customers who switch to another tender, differences in fees and approval rates, refund/dispute behavior, taxes where applicable, implementation and support costs, and customer retention. Use an order-level denominator and comparable cohorts.

A merchant can recover fees while harming the business; a shopper who switches to a cheaper tender may benefit the merchant without paying any surcharge. Measure both outcomes.

## 4A.3 Eligibility is not just a card-brand check

**Rule snapshot reviewed 7 December 2026.** These examples are not a complete rules matrix or legal advice. Confirm effective dates, merchant location, jurisdiction, network rules, acquirer agreement, permitted cost basis and product-specific requirements before every launch.

| Market | Illustrative position | Product consequence |
| --- | --- | --- |
| US, Visa | Eligible credit only; debit and prepaid excluded. Visa's published ceiling is the lower of applicable MDR and 3%, with local restrictions potentially stricter. | Identify funding source; enforce local and network rules and disclose the surcharge before payment. |
| US, Mastercard | Eligible credit only; debit/prepaid excluded. Published brand-level ceiling is the lower of applicable average effective MDR and 4%; product-level calculation differs. | Do not reuse Visa's rules or assume 4% is automatically allowed. Confirm brand/product-level and competing-brand requirements. |
| Australia, before 1 October 2026 (historical) | Designated networks operated under cost-of-acceptance restrictions; debit and credit could be eligible. | Historical example of cost-based rates and co-badged network dependencies, not a launch recommendation. |
| Australia, from 1 October 2026 | RBA regulatory changes enabled eftpos, Visa and Mastercard to introduce no-surcharge rules, effective that date. | Disable surcharging on those networks. Review all other networks separately and do not treat the old cost-based framework as current. |

Sources: [Visa US rules and guidance](https://www.visa.com/en-us/support/visa-rules), [Visa US merchant surcharge Q&A](https://usa.visa.com/content/dam/VCOM/global/support-legal/documents/merchant-surcharging-qa-for-web.pdf), [Mastercard US merchant surcharge rules](https://www.mastercard.com/us/en/business/support/merchant-surcharge-rules.html), [RBA October 2026 FAQs](https://www.rba.gov.au/payments-and-infrastructure/review-of-retail-payments-regulation/2026-03/conclusions-paper/faqs/), [ACCC business guidance](https://www.accc.gov.au/business/pricing/card-surcharges).

**PM requirement:** maintain a versioned rules matrix keyed to the actual merchant and transaction context, with accountable legal/compliance approval, effective dates, supported card products, channels, caps, disclosures, notification requirements, refund rules, and emergency disablement. Ask the acquirer to confirm registration and notification procedures; do not hardcode a universal lead time.

A Visa or Mastercard logo alone cannot identify funding type. A debit card processed using a credit-like interaction is still debit. For wallets and stored credentials, ask the PSP whether reliable underlying funding classification is available before authorization; never infer eligibility from a wallet name or a token prefix. If eligibility or the permissible rate cannot be established, default to no surcharge where the merchant can legally proceed.

## 4A.4 Ownership: merchant, platform and PSP

A direct enterprise merchant may own its own POS and online checkout. A software platform (e.g., restaurant management software) may provide these to many independent merchants. The platform is not necessarily another acquirer. The POS application owns the basket and order; the payment terminal reads cards and runs the payment interaction.

| Actor | Decision or responsibility |
| --- | --- |
| Merchant of record / relevant seller | Choose whether to surcharge and the approved rate; own customer pricing, disclosure, support and business economics, subject to rules and contract. |
| Merchant or ISV/platform product team | Merchant configuration UI, checkout and POS integration, order and refund state, invoice and merchant reconciliation. In a platform, isolate settings per seller/store and confirm actual contractual responsibilities. |
| PSP/acquirer | Expose supported card attributes and payment APIs, terminal capabilities, processing/clearing data, settlement and reporting; agree which validation and network reporting controls it performs. |
| Networks and regulators | Define applicable scheme and legal requirements; issuer decides authorization. |

A merchant owns the commercial choice, not necessarily the calculation software. A PSP may supply a configuration-based calculator or the integration may need its own. Establish the actual boundary before writing requirements. Do not assume the PSP guarantees all compliance.

## 4A.5 Decide and quote before authorizing

For a simple percentage-based policy, only after confirming eligibility and a valid cost basis:

`applied rate = min(merchant configured rate, applicable cost-based limit, applicable scheme and legal caps)`

This is a conceptual guardrail, not a universal formula: rules can prescribe different calculations, competing-brand constraints, exclusions, rounding, and fixed-amount treatment. Use integer minor units and jurisdiction-approved rounding that does not exceed a cap. Interchange++ actual costs can vary and may not be final before authorization; use the documented eligible historical cost basis where required, not an invented exact fee prediction. Never gross up a surcharge past the permitted amount to recover the fee on the surcharge.

Proposed merchant integration contract (not an existing PSP API): quote ID, merchant/store, order ID and version, base amount and currency, eligible card attributes (non-sensitive provider references), selected/allowed route if relevant, applied surcharge, total, policy version, expiration and consent event. Invalidate and re-quote when the basket, tender, merchant context, policy or route changes materially. Do not store raw PAN for this purpose.

### Online flow

1. Finalize eligible purchase amount and present required early disclosures.
2. Shopper selects/enters card through the approved PCI-scoped integration; obtain reliable card attributes from provider.
3. Evaluate policy; show base amount, surcharge and total, and allow payment-method change/cancellation.
4. Shopper confirms; submit authorization for the exact disclosed total and required surcharge metadata. Re-evaluate before a new attempt if the tender changes.
5. Resolve authorization/capture state, update order, issue an itemized receipt, reconcile events. An unknown authorization is not an invitation to retry on another PSP.

### In-store flow

POS sends the purchase amount to the payment terminal. The terminal identifies the card/application and either computes the amount from configured rules or returns attributes to the POS for dynamic calculation. Display and confirm the final total before the payment is authorized; the exact EMV/card acquisition and re-presentation sequence depends on the provider, terminal software and certified flow. Return surcharge and payment references to the POS for the receipt, order and reconciliation. Test standalone terminals and integrated terminals separately; offline or stale rules must not lead to an unverified surcharge.

### Provider example: Adyen (not universal)

Adyen documents [online surcharging](https://docs.adyen.com/online-payments/surcharge) for supported API-only integrations, using card details before payment and integration-side logic; [configuration-based terminal surcharging](https://docs.adyen.com/point-of-sale/surcharge/configuration) at supported account/store/terminal scopes; and [dynamic terminal surcharging](https://docs.adyen.com/point-of-sale/surcharge/dynamic), which uses a card acquisition response and external calculation. See its [compliance guide](https://docs.adyen.com/development-resources/surcharge-compliance/) for responsibilities and reporting. Verify versions, supported credentials, markets and restrictions before selecting an integration. Do not assume an identical flow exists for hosted checkout or every wallet.

A shared merchant-side policy layer across channels can reduce divergent rules, but reuse provider validation and native terminal configuration where suitable; don't build duplicate infrastructure by default.

## 4A.6 Co-badged cards and routing

A co-badged debit card may offer a global scheme and a domestic debit network. Routing eligibility and final funding classification are distinct. For example, US debit is not surchargeable under the cited Visa/Mastercard rules regardless of a credit-like checkout choice.

Historically, suppose a $100 Australian debit transaction could use either a network with a 0.60% eligible cost basis or one with 0.25%. A quote based on the first route may not be appropriate if the second is used. These rates are synthetic, and the former Australian rules are no longer a current launch basis.

Where route-dependent surcharging is permitted, confirm the applicable cost basis and whether the shopper or merchant may select a route. Evaluate: select/lock the route before quoting; use a conservative rate valid across all possible routes if permitted; or re-quote and obtain renewed consent before an affected authorization. Never silently increase a disclosed total or route in a way that violates network choice or eligibility rules. A timeout requires status resolution before retry, not merely a fresh quote.

## 4A.7 Follow the money across the lifecycle

Example: $100 purchase, $2 surcharge, $102 captured, hypothetical 2.5% processing fee on total, no other fees/tax. Settlement net is $99.45 ($102 − $2.55), compared with $97.50 on the same purchase without a surcharge. Incremental recovery is $1.95, not $2.55 and not the entire $2. The surcharge is not a second card charge.

| Event | Merchant PM acceptance criterion |
| --- | --- |
| Authorization | Amount matches consent; persist base, surcharge, total and provider reference. |
| Capture / partial capture | Sum of captured components matches approved totals; allocation is permitted and deterministic. |
| Adjustment / tips / split tender | Verify supported scenarios and eligible base; block unsupported adjustments or re-authorize with consent where permitted. |
| Void / cancellation | Release applicable authorization; no captured surcharge for an uncaptured sale. |
| Full or partial refund | Follow applicable rules/PSP capabilities; preserve allocation and avoid refunding more than captured. |
| Dispute | Link disputed amount and surcharge to the original capture; record dispute fees and liability separately. |
| Settlement and payout | Match capture/refund/dispute events, processing fees, net balance and bank deposit; payout is not authorization. |
| Platform splits | Explicitly allocate surcharge beneficiary, order proceeds, commission and processing fees under the contract. |

For a teaching example with an approved proportional refund policy, a $40 merchandise refund on the $100 order returns $40 + $0.80 surcharge = $40.80. Remaining captured principal is $60 and retained surcharge $1.20 before disputes and fees. Provider processing fee refunds are contract-dependent; don't assume they reverse proportionally.

For a platform, suppose $102 captured, $5 commission and $2.55 processing fees charged to the seller, with seller entitled to surcharge: seller net $94.45, platform $5, fee $2.55. Sum = $102. Adyen's [platform surcharge documentation](https://docs.adyen.com/platforms/online-payments/surcharge) and [in-person documentation](https://docs.adyen.com/platforms/in-person-payments/surcharge) illustrate separate surcharge split handling. Confirm refund and dispute liability separately. See [Chapter 5A](../02-payment-products-and-infrastructure/05a-marketplaces-payfacs-and-funds-flow.md) and [Chapter 16](../04-disputes-reconciliation-and-operations/16-payment-reconciliation-and-payouts.md).

Reconciliation keys: order ID, quote/policy version, payment attempt, provider payment reference, capture/refund/dispute IDs, split reference and settlement/payout IDs. Compare base, surcharge, gross, fees and net separately. Separate shopper surcharge from PSP fees even if both appear in one report. Finance owns the accounting and tax treatment.

## 4A.8 Merchant delivery roadmap and go-live gates

A roadmap is a sequence of usable outcomes, not discovery → PRD → development as generic labels. Illustrative ordering for a US omnichannel merchant with a PSP-supported terminal capability; change it if demand, integration maturity or certification differs. Australia is a disablement/compliance workstream, not a new surcharge launch market under the cited current rules.

| Release | What ships | Dependency / exit gate |
| --- | --- | --- |
| R0 — Readiness | Approved rules and eligible stores/cards, validated cost basis, baseline economics, PSP capability and finance mapping | Legal/acquirer sign-off; prove reliable card classification, capture/refund/split and report fields in sandbox. |
| R1 — In-store pilot | Narrow eligible US credit-only journeys, terminal configuration, disclosure, POS receipt, refunds and reconciliation, kill switch | Shadow eligibility tests; terminal test cases and certification where required; no prohibited charges; finance balances. |
| R2 — Online pilot | Card identification, quote, consent, authorization and order lifecycle; shared policy/versioning where feasible | R0 policy and finance controls reused; test stale quote, changed tender, unknown outcomes, tokens and 3DS. |
| R3 — Platform / omnichannel scale | Seller/store isolation, delegated onboarding, overrides, bulk changes, support and reporting | Pilot evidence; access control tests, payout allocation, audit records and rollback. |
| Parallel — Jurisdiction changes | Disable prohibited configurations, update terminal/online paths, remove stale disclosures and verify no charges after effective date | Effective-date controls; negative tests and audit evidence for affected networks. |

Pilot opt-in merchants/stores with simple transactions. Start with dry-run/shadow decisions (no customer fees), then tightly controlled live traffic, expand by cohort, and generalize only after evidence. No surcharge on unsupported transactions unless separately approved and tested. Rollback must prevent future surcharge collection without losing historical records or refund capability.

**Stakeholder questions:** Legal/acquirer — which jurisdiction, cost basis, registration and disclosures apply? PSP/terminal — when is funding type known and what is the certified flow? Checkout — can the final amount and consent survive retries or tender changes? Finance — how do captures, refunds, disputes, fees and splits reconcile? Commercial — what is the merchant's willingness to absorb conversion losses? Support — how are complaints and refund requests routed?

## 4A.9 What to monitor

| Metric | Definition / decision |
| --- | --- |
| Incremental contribution | Difference in paid-order contribution versus matched baseline, including recovery, processing fees, tender shifts, loss and variable costs. |
| Net cost recovery | Collected surcharge minus refunds and incremental costs attributable to surcharge; define cost lines explicitly. |
| Disclosure abandonment | Unique eligible checkout sessions abandoned after surcharge shown / unique sessions shown surcharge. |
| Paid-order conversion | Paid unique orders / eligible checkout sessions; compare cohorts and account for tender switching. |
| Authorization and latency | Approval rate on comparable attempts, quote latency and terminal interaction time; distinguish pre-auth abandonment. |
| Compliance | Confirmed prohibited or excessive surcharges, missing disclosure/consent and outdated policies; any confirmed breach triggers scoped disablement and review. |
| Financial integrity | Amount and allocation discrepancies by capture/refund/dispute/payout; unresolved exceptions block rollout expansion. |
| Customer impact | Complaints, refund reasons, repeat purchase and payment-method switching. |

Do not optimize surcharge revenue alone. Agree merchant-specific commercial guardrails and severity-based pause criteria before live rollout.

## Check your understanding

1. A US merchant has a 2.5% applicable Visa credit MDR and wants to surcharge 3%. What is the highest rate supported by the cited scheme ceiling before other restrictions? What if the card is debit?
2. Why can a $2 surcharge on a $100 purchase recover less than $2? At a 2.5% processing rate, calculate the incremental recovery.
3. A platform's terminal supports surcharge configuration but online checkout needs integration-side logic. Who owns the policy, implementation and validation? How do you prevent differences?
4. Why is a historical Australian co-badged debit example useful but not a valid current launch plan?
5. The $102 payment is partially refunded by $40.80 under an approved proportional policy. What components remain, and which fee assumptions must be confirmed?
6. What must be proven before moving from a US in-store pilot to online rollout, and which metrics can stop expansion?

**Exercises:** [Worked solutions](../../answers/chapter-exercises.md#04a-card-surcharging-and-cost-recovery).

**Next:** [5. Merchant acquiring](../02-payment-products-and-infrastructure/05-merchant-acquiring-and-onboarding.md).

## Further reading

- [Visa — US merchant surcharge guidance](https://www.visa.com/en-us/support/visa-rules)
- [Mastercard — US merchant surcharge rules](https://www.mastercard.com/us/en/business/support/merchant-surcharge-rules.html)
- [RBA — Removal of card payment surcharges from 1 October 2026](https://www.rba.gov.au/payments-and-infrastructure/review-of-retail-payments-regulation/2026-03/conclusions-paper/faqs/)
- [ACCC — Card surcharges for businesses](https://www.accc.gov.au/business/pricing/card-surcharges)
- [Adyen — Surcharge compliance guide](https://docs.adyen.com/development-resources/surcharge-compliance/)
- [Adyen — Online surcharging](https://docs.adyen.com/online-payments/surcharge)
- [Adyen — In-person surcharge configuration](https://docs.adyen.com/point-of-sale/surcharge/configuration)
- [Adyen — Dynamic surcharging](https://docs.adyen.com/point-of-sale/surcharge/dynamic)

Independent specialist review is pending; no private interview material or merchant contracts are reproduced.
