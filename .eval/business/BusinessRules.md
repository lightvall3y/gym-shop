# Business rules

_Each rule is sourced verbatim, marked verifiable (yes/no), and linked to the components it governs._

### Rule 1

The support chatbot answers questions about products, stock, and return policies; it answers order questions only for logged-in users.

- **Verifiable:** ✅ yes
- **Sources:**
  - `About_the_organisation.md`: "Its AI support chatbot answers questions about products, stock, return policies, and— for logged-in users— their orders."
- **Components:**
  - `apps/web/components/chat-widget::TOOL_LABELS.get_return_policy`, matched on name "return" in TOOL_LABELS.get_return_policy

### Rule 2

The shopping experience does not use real payments, emails, or shipping.

- **Verifiable:** ✅ yes
- **Sources:**
  - `About_the_organisation.md`: "It lets evaluators test a realistic shopping experience without real payments, emails, or shipping."
- **Components:** _no linked components_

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
