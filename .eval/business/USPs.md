# Unique selling propositions

_Each USP is sourced to a business document (verbatim) and mapped to the components that deliver it._

## Shopping and order support chatbot

The chatbot helps shoppers search for products, check stock and return policies, and look up their own orders when logged in.

- **Sources:**
  - `About_the_organisation.md`: "Its support chatbot helps shoppers search for products, check stock and return policies, and—when they are logged in—look up their own orders."
- **Delivered by:**
  - `backend/src/GymShop.Api/Endpoints/OrderEndpoints.cs::OrderEndpoints`, matched on name "order" in OrderEndpoints; endpoint "ord" in route:/api/orders

## Coverage

- **Statements linked to code:** 1 of 3 · rule: 0/2 · usp: 1/1
- **Artifacts reached from the business:** 1 of 155 linkable artifacts in the scan
- **How the links were made:** candidates from names, paths, routes and endpoints in your own code, confirmed by the model.

### Reach by area

- Gym Shop.Api: 1 of 82
- Web: 0 of 64
- Scripts: 0 of 9

### Linked to nothing (2)

- **rule** Shoppers must be logged in to look up their own orders.: 2 candidate(s) were offered and the model confirmed none of them.
- **rule** Purchases in Gym Shop are not real.: This rule says of itself that no machine can check it, so no code implements it and anything the words matched would be a coincidence. Mark it verifiable to have it searched for.

## Gaps

_None. All material was sourced._
