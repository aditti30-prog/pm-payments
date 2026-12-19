# 7A. Network tokenization, FPAN, DPAN and card-on-file credentials

**Part II — Payment Products & Infrastructure** · Read after [Chapter 7: Issuing and tokenization](07-card-issuing-and-tokenization.md)

> **Central idea:** A card account, the card's funding PAN, an EMV network payment token, a device token, and a PSP vault token are related but different objects. Confusing them produces bad designs for recurring payments, card replacement, wallet troubleshooting and fraud controls.

## Learning outcomes

By the end, distinguish FPAN and DPAN, diagram the token provisioning and payment paths, describe a token service provider's role, and decide what to do when a card or device is lost. Explain why a wallet's last four digits can differ from the physical card's.

## 7A.1 One account, several credentials

Think of a customer with one credit-card account and a plastic card. The customer adds that card to a phone and smartwatch and saves it at a merchant. The same underlying funding account can now have **multiple credentials** with different lifecycles. A replacement physical card can change the funding credential while some eligible network-token relationships continue under programme rules. A token can be suspended without necessarily closing the account.

| Term | Plain-English meaning | Typical use / caution |
|---|---|---|
| **PAN** | Primary Account Number used to identify a payment card credential | Its handling creates sensitive-data obligations |
| **FPAN** (funding / financial PAN) | The underlying card PAN associated with the funding card/account; often displayed on the physical card | Distinguish from the bank account number and from device tokens |
| **DPAN** (device PAN) | A device-provisioned network payment token representing the underlying card for eligible transactions | Often has **different last four digits** from the FPAN; device context matters |
| **Network payment token** | EMV payment token issued by a token service programme, used through the payments ecosystem subject to domain restrictions | Can be device-specific or merchant/COF-context-specific; not all network tokens are DPANs |
| **PSP / gateway vault token** | Provider-specific reference to credentials held in a vault | Can be opaque and not routable outside the provider; portability is contractual/technical |
| **Payment Account Reference (PAR)** | Where supported, an identifier that links a PAN to associated payment tokens for permitted use cases | Useful for loyalty/fraud correlation; **not a payment credential** |

For retail implementation, see [Section 7A.8: PAR and omnichannel recognition](#7a8-payment-account-reference-par-recognizing-payment-accounts-across-retail-channels).

The naming of FPAN also varies (funding PAN, financial PAN); in integrations, follow the provider's schema. Never assume a card's display suffix identifies a unique underlying account or that a DPAN works outside its permitted token domain.

## 7A.2 Why network tokenization differs from a vault

A gateway vault can keep raw card data out of merchant systems, but in some setups the gateway retrieves the real PAN and presents it downstream during processing. By contrast, **EMV payment tokens are themselves payment credentials that can travel through compatible acquiring/network infrastructure** under defined restrictions. Token domain controls can limit use to a merchant, device or transaction scenario. The token service provider (TSP) maintains token-to-PAN relationships and lifecycle controls. The issuer and token programme determine eligibility and identity-and-verification needs.

Neither approach alone eliminates PCI DSS considerations, fraud risk or the need to secure transaction keys and authentication data. “Tokenized” is not a synonym for “fraud-proof.”

```mermaid
flowchart TB
    F[Underlying card / FPAN] --> TSP[Token service provider + issuer approval]
    TSP --> D1[Phone token / DPAN A]
    TSP --> D2[Watch token / DPAN B]
    TSP --> M[Merchant network token for card-on-file]
    F --> V[PSP credential vault]
    V --> O[Opaque PSP reference]
    D1 --> CP[Device payment in permitted domain]
    D2 --> CP
    M --> CNP[Eligible online / COF payment]
    O --> GW[PSP-managed payment flow]
```

*Conceptual relationship diagram, not a claim that every account or programme supports all configurations.*

## 7A.3 Provisioning a device token

1. **Cardholder requests provisioning.** For instance, from an issuer app into a supported phone wallet. The wallet or token requestor sends a tokenization request through the relevant scheme/programme.
2. **Token eligibility and identity checks.** Issuer/token systems assess account status and may require cardholder identity verification. The mechanism varies by programme and risk.
3. **TSP provisions a token.** The DPAN (device payment credential) is associated with the FPAN under domain controls and provisioned securely to the device context.
4. **Wallet activation.** The app should distinguish “added to wallet” from “first transaction succeeded.”
5. **Lifecycle management.** Device changes, lost phone, card replacement, issuer account closure, or suspected fraud may trigger token updates/suspension/deletion.

A separate device can receive a separate DPAN associated with the same FPAN. Device-specific tokens explain why customer support cannot safely identify a wallet transaction just by asking for the last four digits printed on the physical card.

## 7A.4 Paying with a token — the money does not come from the token

```mermaid
sequenceDiagram
    participant W as Wallet / device
    participant M as Merchant terminal or app
    participant A as Acquirer / processor
    participant N as Network + token services
    participant I as Issuer
    W->>M: Eligible tokenized credential + transaction proof
    M->>A: Payment request using token information
    A->>N: Route tokenized transaction
    N->>N: Validate token domain / applicable cryptographic data
    N->>I: Authorization context mapped to funding account
    I-->>N: Approve / decline
    N-->>A: Authorization result
    A-->>M: Result
```

The authorization ultimately applies to the customer's underlying funding account/credit line. The merchant often does not see the FPAN. Exact data fields and whether detokenization occurs at the network or issuer boundary vary by programme. A token's cryptographic proof is **transaction-specific**; it should not be reused as a generic stored credential or treated as the same object as a 3DS authentication result.

**Network token vs 3DS:** Network tokens reduce the exposure and misuse potential of card credentials. EMV 3DS is an issuer authentication protocol for relevant online payment flows. They are complementary, not interchangeable. A tokenized online payment may still require 3DS depending on the transaction, rules and issuer.

## 7A.5 Merchant tokens are not the same as device tokens

A merchant may migrate eligible card-on-file traffic to network tokens in order to improve credential security and lifecycle continuity. A device wallet's DPAN is usually restricted to a wallet/device context. A merchant COF network token is restricted to the particular merchant or token-user domain and intended use case. The exact cryptogram/data requirements vary. Don't assume a merchant can extract the DPAN from a customer's phone and use it for arbitrary background recurring charges.

A recurring-payment journey also needs consent and correct cardholder-initiated versus merchant-initiated classification. Network tokenization doesn't itself supply a mandate for future charges.

## 7A.6 PM decisions across the token lifecycle

| Event | Bad product assumption | Requirement to specify |
|---|---|---|
| User freezes physical card | “All wallet tokens must always behave the same” | Determine issuer and programme-specific card/token control semantics and communicate clearly |
| Phone lost | “Close the entire account” | Support suspending that device token while considering other credentials separately |
| Card reissued after expiry | “Ask every subscriber to re-enter card” | Evaluate supported lifecycle updates and continuity, with issuer/risk constraints |
| Shopper reports wrong card last four | “Transaction is fraudulent” | Display safe wallet-token context and appropriate provider references |
| PSP migration | “All stored tokens can be exported” | Assess portability, consent, PCI scope, provider token-to-network-token mapping |
| Suspected token theft | “Token can't be abused” | Domain restrictions, event monitoring, suspension/reprovisioning and incident playbook |

### Worked support example (fictional)

The cardholder sees physical card ending `••42` in their banking app, but a phone-wallet receipt shows `••17`. The merchant's support agent must not conclude that a different person's card was charged. They should use a secure payment reference and provider wallet metadata to identify the tokenized transaction, without asking the customer for a full PAN or token. The issuer/token provider can reconcile the DPAN to the underlying funding account in its permitted system context.

### Worked design example: merchant tokens vs vault tokens

A merchant processes 100,000 eligible recurring attempts a month through one provider. It wants multi-PSP routing. A provider vault token may be usable only at that PSP. A network token might support broader acceptance through capable acquirers, but token-requestor permissions, portability agreements, cryptogram generation, merchant-domain restrictions and scheme support still govern reuse. Before budgeting for migration, demand a sample token inventory and map eligible cohorts, token-provisioning success, cost, performance and recovery plans.

## 7A.7 Product metrics

Separate (a) eligible card share; (b) token provisioning attempts / success; (c) active tokens by domain; (d) tokenized payment share; (e) lifecycle updates processed; (f) subsequent authorization success among comparable cohorts; (g) fraud/chargebacks; (h) support contact rates. Do **not** attribute improved approval entirely to tokenization without accounting for issuer mix, cohort selection, transaction type and simultaneous 3DS/routing changes.

## 7A.8 Payment Account Reference (PAR): Recognizing payment accounts across retail channels

**Merchant problem:** A grocery shopper taps a physical card in store, pays with a phone on another visit, and later buys online using a merchant network token. The visible credentials differ. Matching last four digits, PSP vault tokens or wallet device identifiers cannot reliably connect those purchases.

PAR is an EMVCo-defined, non-financial reference linking a PAN and its associated EMV payment tokens where supported. It is a 29-character uppercase alphanumeric value: a four-character BIN Controller ID followed by a 25-character unique value. The responsible BIN controller establishes the reference; the merchant does not derive it by hashing card numbers. PAR cannot authorize, capture or refund a payment. It is not a bank account number, transaction ID, authentication proof, or unique customer ID.

```mermaid
flowchart TB
    A[Physical card / FPAN] --> P[Same PAR where supported]
    B[Phone wallet / device token] --> P
    C[Watch wallet / separate device token] --> P
    D[Online merchant network token] --> P
    P --> E[Merchant payment-account profile]
    E --> F[Permitted analytics and risk signals]
    E --> G[Explicitly verified loyalty association]
```

### How the merchant receives and uses PAR

1. The shopper initiates a normal card or tokenized payment at the POS or online checkout.
2. The PSP/acquirer routes the credential through the appropriate network and issuer path. The token programme maintains the relevant credential relationships; PAR may be supplied during eligible payment processing or through other supported interfaces.
3. The PSP returns PAR, if available, in a payment response, terminal result, webhook or other documented interface. Availability varies by scheme, issuer, processor, channel and configuration.
4. The merchant validates the provider's field, associates it with its internal payment attempt and tender identifiers, and asynchronously updates an account-level profile. Missing PAR must never prevent a valid payment or order completion.
5. The merchant uses that profile for approved purposes. Loyalty linkage requires an independently established membership association and appropriate permission. A PAR match alone does not authenticate a shopper.

| Identifier | Identifies | Can initiate payment? |
|---|---|---|
| FPAN | Card credential | Yes, subject to payment controls |
| DPAN / merchant network token | Tokenized credential within an allowed domain | Yes, subject to applicable controls |
| PSP vault reference | Provider-managed credential record | Via a supported provider flow, subject to consent and controls |
| PAR | Related payment credentials at the payment-account level | No |
| Merchant customer ID | Merchant-defined customer or membership record | No |
| PSP transaction reference | Particular payment transaction | No; may reference an eligible follow-on operation |

### Omnichannel merchant use cases

| Use case | Product value | Guardrail |
|---|---|---|
| Repeat shopping analytics | Estimate repeat visits and cross-channel overlap for observable payment accounts | Do not report payment accounts as unique people; quantify missing coverage |
| Card-linked loyalty | Reduce repeated loyalty scans after a verified, permitted enrollment | Shared cards and family accounts require explicit conflict policy; do not silently enroll |
| Returns and receipts | Narrow candidate transactions when a shopper changes payment form factor | Verify the order, entitlement and requester; refund using the original transaction and provider rules |
| Fraud and abuse | Correlate velocity and behavior across credentials and channels | Treat PAR as one risk signal; shared accounts can create false positives |
| Customer support | Investigate discrepancies between wallet and physical-card suffixes | Do not reveal another account user's purchase history |
| PSP migration | Assess whether observed accounts can be correlated across providers | Test actual cross-provider coverage; PAR does not make vault tokens portable |

### Provider integration: what to ask for

| Provider / standard | Documented capability or evidence | Merchant action |
|---|---|---|
| Adyen | [Card and shopper identifiers](https://docs.adyen.com/point-of-sale/card-acquisition/identifiers/) describes PAR in ecommerce and eligible Terminal API payment/card acquisition responses; [webhook settings](https://docs.adyen.com/development-resources/webhooks/webhook-types/additional-settings/) describe enabling PAR | Request samples for online, terminal and webhook flows; enable relevant settings and test each acquiring route |
| CyberSource / Visa Acceptance | [Mass transit documentation](https://docs.visaacceptance.com/cybs/experience/merchant/industry/cp-mass-transit/overview-cp-mass-transit/) identifies REST response field `processorInformation.paymentAccountReferenceNumber` when supplied; [Simple Order API field reference](https://developer.cybersource.com/docs/cybs/en-us/api-fields/reference/all/so/api-fields/payment-account-reference.html) documents a separate interface | Confirm exact fields, processor support and retail/ecommerce availability for the contracted integration; transit documentation alone is not proof of universal coverage |
| Stripe | Public merchant-side PAR field and supported channel coverage were not independently verified for this section | Ask for documented API version, field, availability, Stripe Terminal and online coverage; do not substitute card fingerprint for PAR |
| EMVCo | [Payment tokenisation framework and PAR resources](https://www.emvco.com/emv-technologies/payment-tokenisation/) | Review the current framework and PAR white paper; a published standard is not proof of provider deployment |

### Merchant data model and engineering requirements

Keep account linkage separate from the payment ledger and customer identity graph. A minimal observation record might contain `payment_attempt_id`, `merchant_entity_id`, `provider`, `channel`, `scheme`, `par_key` (a governed pseudonymous representation), `observed_at` and `source_event_id`. Maintain a separately permissioned association between a payment-account profile and membership ID, including verification provenance, status and revocation timestamps.

- Normalize only according to the documented format. Never infer PAR from masked PAN, fingerprint or vault token.
- Ingest optional identifiers idempotently; handle late webhooks, duplicates, missing values and conflicting observations. Never overwrite order or settlement identifiers with PAR.
- Keep profile updates off the critical authorization path where possible. If a pre-payment lookup is supported and needed, set a latency budget and fail-open behavior for optional loyalty features.
- Test physical cards, phone/watch wallets, online stored credentials, multiple PSPs, reissues, co-badged cards, shared cards, declines, reversals and offline/late responses. Do not assume PAR survives every card replacement, account change or network transition.
- Restrict account linkage to approved legal entities and purposes. Use access control, retention limits, audit logging and deletion/revocation processes. Consider keyed hashing where appropriate; pseudonymization is not anonymization. Do not send raw PAR to analytics tools or logs without approval.
- [PCI SSC FAQ 1374](https://www.pcisecuritystandards.org/faqs/1374/) addresses PAR's status as PCI account data. PAR alone is not PCI account data as defined there; systems that also handle account data or affect the cardholder-data environment can remain in scope. Privacy, contractual and security obligations still apply. In Singapore, assess applicable [PDPA obligations](https://www.pdpc.gov.sg/overview-of-pdpa/the-legislation/personal-data-protection-act) with privacy/legal teams before using payment-derived identifiers for profiling or loyalty.

### Worked retail case (synthetic, not provider-reported performance)

A retailer has 1,000,000 monthly successful in-store purchases, of which 700,000 lack a membership ID. Assume 60% of those purchases have usable PAR, and 25% of that observable cohort matches an independently verified and permissioned loyalty association.

- Observable unlinked purchases: 700,000 × 60% = 420,000.
- Potential newly attributed purchases: 420,000 × 25% = 105,000.
- Potential membership-attributed share: (300,000 + 105,000) / 1,000,000 = 40.5%, versus 30% initially.

These are attributed transactions, not newly acquired customers or incremental sales. Measure actual incremental contribution in a controlled rollout: incremental gross contribution minus reward liability/cost, incremental provider and engineering costs, fraud losses and support costs. Do not book attribution uplift as revenue.

### PM rollout and success criteria

| Stage | Decision and measurement |
|---|---|
| Discovery | Map missing identity across channels; establish contractual field availability and approved purposes |
| Shadow ingestion | Measure valid PAR observations / eligible successful transactions by scheme, provider and channel; monitor malformed/missing fields and latency |
| Validation | Test known credential pairs and known unrelated/shared-account cases; measure match precision and coverage rather than assuming identity |
| Pilot | Enroll a permissioned loyalty cohort; retain explicit scan fallback and a control group; measure incremental correctly attributed purchases and checkout time |
| Scale | Track redemption economics, incremental contribution, incorrect attribution, complaints, opt-outs and fraud; use feature flags and a rollback plan |

**Build vs buy:** A PSP's account-identifier feed can remove the need for proprietary card-matching logic, but the merchant still owns consent, identity resolution, loyalty entitlements, cross-provider validation and measurement. Assess data availability and portability before paying for a separate identity or orchestration product.

**Practice:** A shopper enrolled a card in loyalty and now uses it through a phone wallet. A second household member shares the card. What should be attributed automatically? What should require verification? How would you measure false linkage and preserve a no-loyalty checkout path?

**Answer prompt:** A supported PAR can correlate the payment account; it cannot tell which household member is shopping. Apply the enrollment and shared-account policy, avoid unauthorized disclosure or automatic personal-profile merging, and measure verified attribution alongside complaints and false matches.

**Further reading (checked 19 December 2026):** [EMVCo tokenisation resources and PAR white paper](https://www.emvco.com/emv-technologies/payment-tokenisation/) · [EMVCo December 2026 technical meeting update](https://www.emvco.com/news-publications/from-emv-chip-to-agentic-payments-highlights-from-the-emvco-vancouver-technical-meeting/) · [Visa API reference and PAR format](https://developer.visa.com/api-reference/installment-transaction-service) · [PCI SSC PAR FAQ](https://www.pcisecuritystandards.org/faqs/1374/). EMVCo's framework v2.4 and updated PAR material support evolving use cases; implementation and coverage remain provider-specific.

## Practice

1. Draw the data model for **account → card credential (FPAN) → token A (phone) / token B (watch) / merchant COF token**. Which statuses should be independently controllable?
2. A customer loses a phone. Which credential(s) should be blocked, by whom, under which risk policy?
3. Why might a wallet's last four digits not match the physical card?
4. Your PSP offers only proprietary vault tokens. What breaks when you introduce a second processor?
5. Name three conditions that would prevent a tokenized payment from succeeding even if the token is active.

**Answer prompts:** Different objects need different status policies; a DPAN is a token; vault tokens may not travel; funding status, domain/cryptogram checks, 3DS/authentication and issuer authorization are independent possible blockers.

**Exercises:** [Worked solutions](../../answers/chapter-exercises.md#07a-network-tokens-and-card-credentials) (companion answer key; review your reasoning before opening).

> **Version anchor (16 November 2026):** [EMVCo](https://www.emvco.com/emv-technologies/payment-tokenisation/) lists the Payment Tokenisation Technical Framework **v2.4, published 9 July 2026**. A published technical framework does not mean every issuer, network TSP, PSP or merchant supports every token lifecycle function. Verify domain and implementation details.

**Next:** [8. Wallets, QR and alternative methods](08-wallets-qr-and-alternative-payment-methods.md).

## Further reading

- [EMVCo — Payment tokenisation overview and specification links](https://www.emvco.com/emv-technologies/payment-tokenisation/)
- [Visa — In-app provisioning and FPAN/DPAN](https://developer.visa.com/capabilities/visa-in-app-provisioning/docs-getting-started)
- [Thredd — Support for Financial PANs and Device PANs](https://docs.thredd.ai/More_Information/DPAN_FPAN.htm)
- [Mastercard Gateway — Device-specific number and payment account reference fields](https://ap.gateway.mastercard.com/api/documentation/apiDocumentation/rest-json/version/72/operation/Browser%20Payment%3A%20%20Update.html?locale=en_US)
- [Adyen — Network tokenization](https://docs.adyen.com/online-payments/network-tokenization/)
