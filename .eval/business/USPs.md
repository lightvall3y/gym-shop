# Unique selling propositions

_Each USP is sourced to a business document (verbatim) and mapped to the components that deliver it._

## Webshop test target for Eva

Gym Shop provides a mock online store for evaluating webshop flows and bugs.

- **Sources:**
  - `About_the_organisation.md`: "Gym Shop is a mock online store for gym clothes, shoes, and accessories, built as a test target for Eva. People can browse products, use a cart and checkout, and view order history, but purchases are not real."
  - `About_the_organisation.md`: "It is used to test Eva against webshop flows and bugs."
- **Delivered by:** _no linked components_

## Support chatbot

The support chatbot answers questions about products, stock, return policies, and—when the user is logged in—their own orders.

- **Sources:**
  - `About_the_organisation.md`: "Its support chatbot answers questions about products, stock, return policies, and—when a user is logged in—their own orders."
- **Delivered by:** _no linked components_

## Repeatable evaluation data

Seeded data can be reset to the same users, products, stock, and orders.

- **Sources:**
  - `repository/README.md`: "Seeded, resettable data.** `POST /api/admin/reset` restores the exact same users, products, stock and orders."
  - `repository/README.md`: "**Seeded, resettable data.** `POST /api/admin/reset` restores the exact same users, products, stock and orders."
- **Delivered by:**
  - `backend/src/GymShop.Api/Admin/AdminEndpoints.cs::AdminEndpoints`, matched on name "admin" in AdminEndpoints; endpoint "reset" in route:/api/admin/reset

## Switchable known defects

Known defects can be switched on and off at runtime so Eva can be checked for finding them.

- **Sources:**
  - `repository/README.md`: "**Deliberate-bug toggles.** Switch known defects on and off at runtime and check that Eva finds them."
- **Delivered by:** _no linked components_

## Stable interactive selectors

Every interactive element has a data-testid.

- **Sources:**
  - `repository/README.md`: "**Stable selectors.** Every interactive element has a `data-testid`."
- **Delivered by:** _no linked components_

## Coverage

- **Statements linked to code:** 6 of 11 · rule: 5/6 · usp: 1/5
- **Artifacts reached from the business:** 4 of 155 linkable artifacts in the scan
- **How the links were made:** candidates from names, paths, routes and endpoints in your own code, confirmed by the model.

### Reach by area

- Gym Shop.Api: 3 of 82
- Web: 1 of 64
- Scripts: 0 of 9

### Linked to nothing (5)

- **usp** Webshop test target for Eva: 2 candidate(s) were offered and the model confirmed none of them.
- **usp** Support chatbot: 1 candidate(s) were offered and the model confirmed none of them.
- **usp** Switchable known defects: 1 candidate(s) were offered and the model confirmed none of them.
- **usp** Stable interactive selectors: The only words that matched a name, path or route are too short to mean one thing (data), and a three- or four-letter stem matches by accident across two languages. Something longer has to match the same artifact.
- **rule** Purchases are not real: the store does not take payments, send emails, or ship items.: 6 candidate(s) were offered and the model confirmed none of them.

## Gaps

_None. All material was sourced._
