# EMI Pilot | AI build log

**Would I renew an offer that sold 20 more mattresses?** I would stop it. In the Nila Sleep simulation, the extra margin fell ₹4,31,550 short of the increase in discounts and fees. The campaign still had ₹14,400 left in its budget.

Nila Sleep is fictional. All trial data and results are synthetic. No merchant account was accessed.

## How I chose the problem

I compared seven ideas and tried three prototypes. Could a fixed rule make the same decision? For phone rebates, the invoice already identified the eligible device. For catering bills, AI read more staff notes correctly, yet missed the same five unsafe cases as spelling rules. A signed count still determined the bill.

EMI left a harder question. [Duroflex varies offer terms by price](https://www.duroflexworld.com/pages/duroflex-offers). How many shoppers would have paid in full anyway? I corrected my first estimate after checking [Razorpay’s fee and discount breakdown](https://razorpay.com/docs/payments/offers/no-cost-emi/faqs/). In my example, switching to six months adds ₹250 in fees and ₹900 in discounts. Four switches cost ₹4,600. One new sale earns ₹3,850.

## What I used and what I decided

- **My decisions** included choosing the funding question, keeping three months available to everyone, requiring fresh approval after edits and retaining the comparison the model lost. I recorded the narration.
- **Claude and ChatGPT** helped research alternatives, draft material and critique each other’s recommendations. I rejected an AI-assisted plan that assumed a new merchant already had 12 trials. Without comparable evidence, EMI Pilot shows only the break-even calculation.
- **OpenAI Codex** implemented the HTML and JavaScript prototype, Python simulation, SQL reconciliation and automated tests. AI also assisted with writing, slide production, artwork, music and video editing.

## Where the model changed the decision

Ridge regression estimated the increase in conversion from price, category and prior EMI calculator use across 50 simulated trials. The comparison rule assumes 50 extra orders per 10,000 once calculator use reaches 25%.

| Calculator use | Fixed rule | Model and feasibility check |
| --- | --- | --- |
| 30% | Test | Skip. Detecting the predicted lift needs 82,227 shoppers per group. Only 40,000 are available. |
| 48% | Test | Request approval. The model predicts 56 extra orders per 10,000 against 13 needed to break even. |

The simulated agent drafts the split and spending limit. At 47% six-month uptake, the buffered estimate rises to ₹4,65,300 against a ₹3,60,000 cap. The prototype cancels approval. It cannot launch a live offer or expand one.

## What I rejected and how to reproduce it

**I rejected the model’s +₹18.58 forecast as a basis for renewal.** Shoppers were assigned before seeing offers. After returns, counting non-buyers at zero, the trial showed −₹10.79 per assigned shopper. The model missed the shift in payment methods. I paused forecasts.

**I also rejected the first wording check.** It accepted a deliberately reversed sign. The prototype uses saved ChatGPT drafts offline. An optional on-device model selects from approved sentences. Here is the key instruction from the prompt.

> Reply with exactly one sentence from context, then one from metric, then one from next. Copy those sentences verbatim, separated by single spaces.

Choose **Try a reversed sign** in the result’s wording check. The revised validator checks whole sentences against the ledger, including amount, sign, unit and action. It fell back to verified text for all 33 faulty drafts in Node.js tests.

## What would change my mind?

Under stable simulated demand, the rule earned ₹1.49 per available shopper slot versus ₹0.97 for the model. Only afterwards did I compare equal trial counts. Across 1,589 selections each, the model picked 6 expected losses versus 87 for the rule. Reversing the signal flipped that to 631 versus 434.

I’d first check feasibility with three consenting brands. Then I’d set equal budgets and a fixed rule before comparing new campaigns. I’d keep the rule unless the model earned more contribution per eligible campaign without increasing the loss rate.
