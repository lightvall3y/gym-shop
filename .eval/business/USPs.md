# Unique selling propositions

_Each USP is sourced to a business document (verbatim) and mapped to the components that deliver it._

## Realistic shopping without real-world transactions

Gym Shop lets evaluators test a realistic shopping experience without real payments, emails, or shipping.

- **Sources:**
  - `About_the_organisation.md`: "Gym Shop is a test webshop for gym clothes, shoes, and accessories, with a product catalog, cart, login, mock checkout, and order history."
  - `About_the_organisation.md`: "It lets evaluators test a realistic shopping experience without real payments, emails, or shipping."
- **Delivered by:** _no linked components_

## AI support chatbot

The chatbot answers questions about products, stock, return policies, and logged-in users’ orders.

- **Sources:**
  - `About_the_organisation.md`: "Its AI support chatbot answers questions about products, stock, return policies, and— for logged-in users— their orders."
- **Delivered by:**
  - `apps/web/components/chat-widget::TOOL_LABELS.get_return_policy`, matched on name "return" in TOOL_LABELS.get_return_policy

## Coverage

- **Statements linked to code:** 2 of 4 · rule: 1/2 · usp: 1/2
- **Artifacts reached from the business:** 1 of 73 linkable artifacts in the scan
- **How the links were made:** candidates from names, paths, routes and endpoints in your own code, confirmed by the model.

### Reach by area

- Web: 1 of 64
- Scripts: 0 of 9

### Linked to nothing (2)

- **usp** Realistic shopping without real-world transactions: 1 candidate(s) were offered and the model confirmed none of them.
- **rule** The shopping experience does not use real payments, emails, or shipping.: No artifact mentions any of: doe, email, evaluator, experience, let, payment, real, realistic, shipp, shopp, test.

## Gaps

_None. All material was sourced._
