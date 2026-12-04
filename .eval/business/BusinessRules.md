# Business rules

_Each rule is sourced verbatim, marked verifiable (yes/no), and linked to the components it governs._

### Rule 1

For logged-in users, order lookup returns only that user's own orders.

- **Verifiable:** ✅ yes
- **Sources:**
  - `About_the_organisation.md`: "Its support chatbot answers questions about products, stock, return policies, and—when a user is logged in—their own orders."
  - `repository/README.md`: "Tools: `search_products`, `check_stock`, `get_return_policy`, and for logged-in users `list_my_orders` and `get_order_status` (which only returns the caller's own orders)."
- **Components:**
  - `backend/src/GymShop.Api/Chat/ChatService.cs::ChatService`, matched on name "search_products" in the code of backend/src/GymShop.Api/Chat/ChatService.cs

### Rule 2

Purchases are not real: the store does not take payments, send emails, or ship items.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "like a real webshop (catalog, cart, login, checkout, order history, AI support chatbot), but nothing is real:"
  - `repository/README.md`: "no payments, no emails, nothing ships."
- **Components:** _no linked components_

### Rule 3

A cart line can contain at most 10 items.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "Cart rules: max 10 per line, stock is checked on add and on checkout, shipping is €7.90 (free from €100)."
- **Components:**
  - `apps/web/app/cart/page::CartPage`, matched on named by the model while reading the business documents

### Rule 4

Stock is checked when an item is added to the cart and again at checkout.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "Cart rules: max 10 per line, stock is checked on add and on checkout, shipping is €7.90 (free from €100)."
- **Components:**
  - `apps/web/app/cart/page::CartPage`, matched on named by the model while reading the business documents

### Rule 5

Shipping costs €7.90 and is free for orders from €100.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "Cart rules: max 10 per line, stock is checked on add and on checkout, shipping is €7.90 (free from €100)."
- **Components:**
  - `apps/web/app/cart/page::CartPage`, matched on named by the model while reading the business documents

### Rule 6

Orders that have not shipped can be cancelled.

- **Verifiable:** ✅ yes
- **Sources:**
  - `repository/README.md`: "`/account` | Log in / register, profile, order history, cancel orders that haven't shipped"
- **Components:**
  - `backend/src/GymShop.Api/Endpoints/OrderEndpoints.cs::OrderEndpoints`, matched on name "order" in OrderEndpoints; endpoint "cancel" in route:/api/orders/*/cancel; endpoint "ord" in route:/api/orders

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
