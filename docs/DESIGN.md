# Bookbay Versioned API Core — Software Design Document

| | |
|---|---|
| **Status** | Target design. The current-system diagram in §3 stays the locked baseline. |
| **Last updated** | 2026-12-02 |

## 1. Introduction & Objectives

Bookbay connects students who are selling used textbooks with buyers at nearby universities. One FastAPI deployment and PostgreSQL have served the mobile application for three years. A distribution partner needs a generated client against a contract that can freeze this quarter. The installed mobile app cannot be force-upgraded, and that client remains active for at least six months. Each listing is normally one physical book, so a second order from a retried checkout becomes a second charge that support must undo by hand.

This document records the target low-level design for that migration. The functional requirements below are the ones on the whiteboard. §2 records the versioning, action, idempotency, and boundary choices that satisfy them. The design does not split the current handlers into more files for its own sake.

| ID | Functional requirement | Design outcome |
|---|---|---|
| FR-1 | Preserve existing endpoint URLs, status behavior, and response shapes for six months. | Legacy routes stay mounted at their current paths. Adapters keep today’s status codes and bodies, including HTTP 200 error documents. §5. |
| FR-2 | Expose a stable, versioned REST surface for users, listings, orders, cancellations, and refunds. | `/v2` covers those five areas and no others. Favorites, reviews, and search stay legacy. §6.1. |
| FR-3 | Use one documented pagination, filtering, and sorting convention across collection endpoints. | Every `/v2` collection uses the same query parameters, envelope, allow-lists, and cursor. §6.2. |
| FR-4 | Return every new-surface error with an appropriate HTTP status and a stable machine-readable code. | `/v2` returns problem details. `code` is stable. The 500 body carries no exception text. §6.4. |
| FR-5 | Make order creation on both legacy and new surfaces safely retryable without producing two orders. | One `checkout_key` unique index covers mobile cart retries and partner idempotency keys. Both adapters call `CheckoutService`. §7. |
| FR-6 | Publish an accurate frozen OpenAPI contract with stable schemas and operation identifiers. | The published document contains only `/v2`, named schemas, and immutable `operationId`s. §6.5. |
| FR-7 | Enforce valid order transitions and existing buyer, seller, and administrator authorization rules. | `OrderPolicy` is the only place that allows a transition. Authorization matches the roles enforced today, including the existing support role where it already acts with an administrator. §6.6 and §6.7. |
| FR-8 | Keep validation, serialization, service behavior, and error mapping unit-testable without database or network access. | Those four layers are pure or depend on in-memory ports. §8. |

## 2. Decisions

### 2.1 Versioning — path `/v2` beside an unversioned legacy surface

The mobile application already calls unversioned paths such as `POST /createOrder`, `GET /getUser`, and `GET /listings/{id}`. Those paths remain the legacy contract for six months. The partner contract is served at `/v2` on the same FastAPI process.

Path versioning is the boundary that can freeze. A generated client, a log line, and a cache key all see the version without a custom header. The mobile app does not have to send a version header to keep today’s behavior.

Header or content negotiation was set aside. Both clients would share one path, and staying on the old contract would require the installed app to send a header it does not send today.

The filename `routes_v1.py` is historical. It does not mean the public API is `/v1`. Renaming those URLs to `/v1/...` would break the installed app, so the legacy surface stays unprefixed.

Once `/v2` is published it is frozen for the quarter. Additive response fields are allowed. A field rename, a status-code change, or a removed field is a future `/v3`, not an edit to `/v2`.

### 2.2 Action modeling — legacy verbs stay; `/v2` names the resource the action creates

Legacy verb routes stay exactly as they are: `POST /createOrder`, `POST /order/{id}/pay`, `POST /order/{id}/cancelOrder`.

On `/v2` the partner talks to the five areas named in FR-2. Payment stays a sub-resource of an order because it is the existing transition into `paid`, which refunds already depend on. It is not a sixth product area.

| Area | Partner requests | Action that is stored |
|---|---|---|
| Users | `POST /v2/users`, `GET /v2/users/me`, `PATCH /v2/users/me`, `DELETE /v2/users/me`, and `/v2/users/me/addresses` | The account and the addresses checkout already requires the buyer to own. |
| Listings | `GET/POST /v2/listings`, `GET/PATCH/DELETE /v2/listings/{listingId}` | The listing. Delete remains a soft status change to `deleted`. |
| Orders | `POST /v2/orders`, `GET /v2/orders/{orderId}`, `GET /v2/orders`, `POST /v2/orders/{orderId}/payments` | The order. Pay records a payment and moves the order to `paid`. |
| Cancellations | `POST /v2/orders/{orderId}/cancellations`, `GET /v2/orders/{orderId}/cancellations` | One cancellation for that order. A retry replays it. |
| Refunds | `POST /v2/refunds`, `GET /v2/refunds`, `GET /v2/refunds/{refundId}`, `POST /v2/refunds/{refundId}/approval`, `POST /v2/refunds/{refundId}/rejection` | The refund, then the approval or rejection decision. |

`POST /v2/orders` takes `addressId` and `items[]` of `{listingId, quantity}`. The partner does not call the legacy cart verbs. The mobile app keeps `POST /createCart` and `POST /createOrder`.

A single `PATCH /v2/orders/{id}` with a status enum was set aside. Pay, cancel, and refund carry different bodies, different callers, and different idempotency keys. One patch document would hide which transition the partner retried.

A separate `POST /v2/checkout` RPC was set aside. The partner would then have two names for one order. Creating the order resource is the checkout.

### 2.3 Idempotency — domain identity for mobile, HTTP key for the partner, one transaction

Two different clients retry checkout.

The installed app does not send an idempotency header. Production already showed the failure mode: the same user, cart, and cart version committed twice within seconds of a timeout. The identity of that action is therefore `(user id, cart id, cart version)`. A new column `orders.checkout_key` stores `userId:cartId:cartVersion` for every order created after this design ships. A unique index on `checkout_key` makes the second insert fail inside the database. Historical rows leave `checkout_key` null. PostgreSQL unique indexes allow many nulls, so the two orders that already exist do not have to be rewritten or deleted. Order rows are retained for seven years either way.

The partner sends `Idempotency-Key` on `POST /v2/orders`. A missing key is 400 `idempotency_key_required`. The order stores `checkout_key = userId:idem:{idempotencyKey}` for the life of the order, so a retry still resolves to the same order after the seven-day HTTP replay row has expired. The server also stores the request hash, the HTTP status, and the response body for at least seven days, scoped to the authenticated user, the method, and the path template. The same key and the same body replay that stored response. The same key and a different body return 409 `idempotency_conflict`. The idempotency row and the order row commit in one transaction. A crash cannot leave a stored success without an order, or an order that the retry cannot find.

The same header is required on the other unsafe `/v2` posts (payment, cancellation, refund request, approval, rejection). Those actions have their own domain identity in addition to the header: one captured payment per order, one cancellation per order, and the refund’s own id for approval and rejection. FR-5’s “never two orders” rule is the checkout key. The other posts use the header so a timeout replays one decision.

Cart edits already increment `cart.version`. A checkout after an edit is a different action and may create a new order. A retry of the pre-edit request still resolves to the original order through `checkout_key`.

Payment on `/v2` uses the same HTTP idempotency record. The domain backstop is one captured payment per order, so two overlapping captures cannot both commit. Legacy `POST /order/{id}/pay` keeps its current response bodies. Closing the legacy payment race is a later change. The requirement names checkout.

Notifications run only after the checkout transaction commits. A notification failure does not roll the order back and does not add latency to the partner or mobile response.

### 2.4 Dependency boundaries — four seams, introduced only where the contract needs them

| Seam | Owns | Must not own |
|---|---|---|
| Router | HTTP mapping, status codes, schema binding, auth dependency | Stock rules, SQL, idempotency comparison |
| Schema | The frozen request and response documents for `/v2` | Sessions, side effects |
| Application service | Checkout, listing, user, cancellation, and refund decisions; when the transaction commits; when a notification is allowed | FastAPI types, response field names, legacy float-versus-string formatting |
| Order policy | Which order and refund transitions are legal, and which role may perform them | SQL, JSON, HTTP status codes |
| Error mapper | Domain error to problem details, and domain error to a legacy body | I/O of any kind |
| Repository | Loading and saving rows behind a small interface | HTTP status, JSON names, notification delivery |

The legacy routers are adapters. `POST /createOrder` calls `CheckoutService` and then renders the dictionary the mobile app already parses. The `/v2` routers call the same services and render the partner schemas. Formatting stays in the adapter so validation, serialization, the service, and the error mapper can be tested without a database or a socket (FR-8).

Favorites, reviews, catalog search, and the admin list stay on the legacy routes. FR-2 does not put them on the versioned surface. Moving those handlers into new files does not stabilize a contract.

## 3. Current System (locked baseline)

The diagram in this section is the system already drawn and locked on the whiteboard. The repository implements that design. The target design in §4 is what replaces it on the board.

`main.py` builds the FastAPI application and includes `routes_v1.py` (24 user and order handlers) and `routes_misc.py` (19 listing, search, cancellation, and refund handlers). Both modules take a SQLAlchemy session from `db.py`, query `models.py` directly, decide business rules in the handler, and build response dictionaries by hand. `schemas.py` holds nine Pydantic models. Several listing and order handlers still accept raw dictionaries or return ORM-derived dictionaries. `auth.py` decodes the OAuth2 token. Role checks live inside individual handlers. `errors.py` has three helpers used by only part of `routes_v1.py`. Other handlers return their own error bodies or let exceptions escape. Both route modules schedule `notifications.py` after selected order operations.

### 3.1 Architecture diagram (current system)

```mermaid
flowchart LR
    main["main.py<br/><i>FastAPI bootstrap</i>"]
    routes_v1["routes_v1.py<br/><i>2,300 lines, 24 handlers</i>"]
    routes_misc["routes_misc.py<br/><i>1,700 lines, 19 handlers</i>"]
    schemas["schemas.py<br/><i>9 partial Pydantic models</i>"]
    auth["auth.py<br/><i>OAuth2 and role checks</i>"]
    errors["errors.py<br/><i>3 response helpers</i>"]
    db["db.py<br/><i>session dependency</i>"]
    models["models.py<br/><i>14 SQLAlchemy entities</i>"]
    notifications["notifications.py<br/><i>BackgroundTasks callbacks</i>"]
    main --> routes_v1
    main --> routes_misc
    routes_v1 --> schemas
    routes_misc --> schemas
    routes_v1 --> auth
    routes_misc --> auth
    routes_v1 --> errors
    routes_v1 --> db
    routes_misc --> db
    routes_v1 --> models
    routes_misc --> models
    db --> models
    routes_v1 --> notifications
    routes_misc --> notifications
```

| Component | Role |
|---|---|
| main.py | FastAPI bootstrap |
| routes_v1.py | 2,300 lines, 24 handlers |
| routes_misc.py | 1,700 lines, 19 handlers |
| schemas.py | 9 partial Pydantic models |
| auth.py | OAuth2 and role checks |
| errors.py | 3 response helpers |
| db.py | session dependency |
| models.py | 14 SQLAlchemy entities |
| notifications.py | BackgroundTasks callbacks |

The line counts above are the production modules on the locked board. This repository contains the same 43 handlers in compact form, mapped as in the table in §3.3.

### 3.2 Known limitations the target design closes

Clients receive different field names for the same listing depending on which route produced it, so a generated partner model cannot represent every variant. Collection endpoints use three pagination styles with different defaults, limits, and end-of-list signals: page and size on `GET /getUserOrders`, an id cursor on `GET /listings/all`, and offset and limit on `GET /search`. Failed requests come back as HTTP 200 error bodies, as conventional 4xx responses, or as uncaught 500 responses that include internal exception text. Mobile checkout sometimes passes the client’s three-second timeout after the database commit. In two confirmed cases the automatic retry committed another order for the same user, cart, and cart version. Route tests need a live database because assertions target hand-built dictionaries and the handler is the only place the rule exists.

`POST /createOrder` copies `cart.version` onto the order and then always inserts. Nothing looks for an existing order with that version, and `orders` has no unique identity for the attempt. The same gap exists under concurrency: two overlapping requests can both pass the read and both commit. Listing quantity is read and written without a row lock or a conditional update, so the last copy of a book can also be sold twice.

### 3.3 Where the current code lives

| Component | Implementation |
|---|---|
| main.py | `app/__init__.py`, `app/main.py` |
| db.py | `app/db.py` |
| models.py | `app/models.py` |
| schemas.py | `app/schemas.py` |
| auth.py | `app/auth.py` |
| errors.py | `app/errors.py` |
| notifications.py | `app/notifications.py` |
| routes_v1.py | `app/routes_v1.py` |
| routes_misc.py | `app/routes_misc.py` |

## 4. Target Low-Level Architecture

One FastAPI process remains. PostgreSQL remains the only data store. No new distributed platform is introduced.

```mermaid
flowchart LR
    subgraph edge [HTTP]
        legacy["Legacy adapters<br/>current paths and bodies"]
        v2["Partner routers /v2<br/>response schemas"]
        problems["Problem details<br/>/v2 only"]
    end

    subgraph app [Application]
        checkout["CheckoutService"]
        catalog["ListingService"]
        usersvc["UserService"]
        aftersale["Cancellation and RefundService"]
        policy["OrderPolicy<br/>transitions and roles"]
    end

    subgraph ports [Ports]
        orders[("OrderRepository")]
        listings[("ListingRepository")]
        accounts[("UserRepository")]
        keys[("IdempotencyStore")]
        notify[("NotificationPort")]
    end

    subgraph data [PostgreSQL]
        tables["Existing 14 tables<br/>plus checkout_key<br/>plus idempotency_records"]
    end

    mobile["Mobile app<br/>six-month window"] --> legacy
    partner["Partner client<br/>frozen /v2"] --> v2
    legacy --> checkout
    v2 --> checkout
    v2 --> catalog
    v2 --> usersvc
    v2 --> aftersale
    v2 --> problems
    checkout --> policy
    aftersale --> policy
    checkout --> orders
    checkout --> listings
    checkout --> keys
    catalog --> listings
    aftersale --> orders
    aftersale --> keys
    aftersale --> notify
    usersvc --> accounts
    checkout --> notify
    orders --> tables
    listings --> tables
    accounts --> tables
    keys --> tables
```

Request path for a partner call:

1. The `/v2` router authenticates with the existing OAuth2 dependency and validates the body against a Pydantic request model.
2. The router calls an application service with domain values (ids, decimals, the idempotency key, the user id).
3. The service works only with repository and idempotency ports. It commits the transaction, then invokes `NotificationPort` when the use case says a notification is due.
4. The router maps the domain result to a response model, or maps a domain error to problem details.

Request path for mobile checkout:

1. `POST /createOrder` still accepts today’s body and still requires the same bearer token.
2. The legacy adapter calls `CheckoutService` with the cart id, address id, and user id. It does not pass an HTTP idempotency key.
3. The service enforces `checkout_key`.
4. The adapter renders the current success document: `orderId`, `cartId`, `cartVersion`, `status`, `total` as a JSON number, `createdAt`. On a retry it renders that same document for the original order, still with HTTP 200.

`NotificationPort` is implemented with the existing background-task callback and a separate database session. The request does not wait for it. That keeps order-creation latency inside the 700 ms p95 budget and keeps the mobile three-second timeout from including mail or insert work that is not the order itself.

## 5. Versioning and Compatibility

| Surface | Lifetime | Contract rule |
|---|---|---|
| Unversioned legacy routes | At least six months from partner launch | Paths, query names, success bodies, and today’s error bodies stay. Handlers may delegate to a service. The bytes the client branches on stay. |
| `/v2` | Frozen this quarter | Response models are the contract. Breaking changes wait for `/v3`. |
| Shared domain | From the checkout change onward | Stock rules and checkout identity live in one service so the two surfaces cannot drift. |

The one intentional legacy behavior change is the duplicate checkout. The first `POST /createOrder` is unchanged. A later call for the same user, cart, and cart version returns the original `orderId` and does not decrement stock again. Mobile code that treats HTTP 200 as success continues to work. Mobile code that assumed every HTTP 200 minted a new id was observing the defect this design removes.

Legacy error documents stay on the legacy routes. `GET /listings/{id}` for a missing id still returns HTTP 200 with an error object. `POST /createOrder` for an empty cart still returns the current `errors.bad_request` body. Changing those statuses would be a silent mobile break, and the partner never calls those routes.

Deprecation headers may be added on legacy responses during the window. Removal of a legacy route waits until the six-month window has closed. Logging of legacy traffic (path, status, client user-agent) is how the team decides that the tail is actually gone. Log retention stays 30 days, so the deprecation decision uses a rolling month of traffic, not a new analytics store.

## 6. Partner Contract

### 6.1 Resources on the versioned surface

FR-2 names five areas. The frozen surface is exactly those areas, plus payment as the order transition into `paid`. Favorites, reviews, suggestions, categories, and the unversioned search route stay legacy.

| Method and path | Success | `operationId` |
|---|---|---|
| `POST /v2/users` | 201 `User` | `createUser` |
| `GET /v2/users/me` | 200 `User` | `getCurrentUser` |
| `PATCH /v2/users/me` | 200 `User` | `updateCurrentUser` |
| `DELETE /v2/users/me` | 200 `User` | `deactivateCurrentUser` |
| `GET /v2/users/me/addresses` | 200 collection of `Address` | `listMyAddresses` |
| `POST /v2/users/me/addresses` | 201 `Address` | `createMyAddress` |
| `PATCH /v2/users/me/addresses/{addressId}` | 200 `Address` | `updateMyAddress` |
| `DELETE /v2/users/me/addresses/{addressId}` | 204 | `deleteMyAddress` |
| `GET /v2/listings` | 200 collection of `Listing` | `listListings` |
| `POST /v2/listings` | 201 `Listing` | `createListing` |
| `GET /v2/listings/{listingId}` | 200 `Listing` | `getListing` |
| `PATCH /v2/listings/{listingId}` | 200 `Listing` | `updateListing` |
| `DELETE /v2/listings/{listingId}` | 200 `Listing` | `deleteListing` |
| `POST /v2/orders` | 201 `Order`, or 200 on replay | `createOrder` |
| `GET /v2/orders` | 200 collection of `Order` | `listOrders` |
| `GET /v2/orders/{orderId}` | 200 `Order` | `getOrder` |
| `POST /v2/orders/{orderId}/payments` | 201 `Payment`, or 200 on replay | `createPayment` |
| `POST /v2/orders/{orderId}/cancellations` | 201 `Cancellation`, or 200 on replay | `createCancellation` |
| `GET /v2/orders/{orderId}/cancellations` | 200 `Cancellation` | `getCancellation` |
| `POST /v2/refunds` | 201 `Refund`, or 200 on replay | `createRefund` |
| `GET /v2/refunds` | 200 collection of `Refund` | `listRefunds` |
| `GET /v2/refunds/{refundId}` | 200 `Refund` | `getRefund` |
| `POST /v2/refunds/{refundId}/approval` | 200 `Refund` | `approveRefund` |
| `POST /v2/refunds/{refundId}/rejection` | 200 `Refund` | `rejectRefund` |

`DELETE /v2/users/me` sets `active` to false and returns the user. It does not remove orders or refunds. Those records are retained for seven years.

`POST /v2/orders` body is `addressId` plus `items[]` of `{listingId, quantity}`. `Idempotency-Key` is required. A replay of a stored 201 is returned as 200 with the same order document, so a generated client can tell “created now” from “already created” without parsing the body.

Listing create, fetch, update, and list all return the same `Listing` schema. Delete sets `status` to `deleted` and returns that listing. An unknown `bookId` on create is 404 `not_found`.

### 6.2 One collection convention

Every collection on `/v2` accepts the same query parameters and returns the same envelope. Page numbers and offsets are not part of `/v2`.

| Parameter | Rule |
|---|---|
| `limit` | Integer. Default 20. Minimum 1. Maximum 100. |
| `cursor` | Optional opaque string. Absent means the start of the filtered, sorted sequence. |
| `sort` | One field from that operation’s allow-list. |
| `order` | `asc` or `desc`. |
| Filters | Only the parameters published for that operation. A buyer’s own list is already scoped to that buyer. |

```json
{
  "data": [],
  "limit": 20,
  "nextCursor": null
}
```

`nextCursor` is null at the end of the list. The cursor carries the sort values, the `id` tie-break, and a fingerprint of `sort`, `order`, and the active filters. Replaying a cursor under a different filter or sort is 400 `invalid_cursor`. An unknown `sort` field is 400 `invalid_sort`. An unknown query parameter is 400 `invalid_query`. None of these echo a parser exception.

| Collection | Default sort | Sort allow-list | Filter allow-list |
|---|---|---|---|
| `listListings` | `createdAt` ascending | `createdAt`, `price` | `status` (default `active`), `sellerId`, `bookId`, `condition`, `q` |
| `listOrders` | `createdAt` descending | `createdAt` | `status`. Administrator and support may also pass `buyerId`. |
| `listRefunds` | `createdAt` descending | `createdAt` | `status`. Administrator and support may also pass `buyerId`. |
| `listMyAddresses` | `id` ascending | `id` | None. The same envelope still applies. |

`q` on listings is a case-insensitive match against title, author, and ISBN. Equality filters use the field name as the query parameter (`status=paid`). This is the only filtering and sorting convention on the new surface. `GET /getUserOrders`, `GET /listings/all`, and `GET /search` keep page/size, id cursor, and offset/limit.

### 6.3 One listing schema

`Listing` is the only listing document on `/v2`. Create, fetch, and list all return it. Field names are camelCase so the generated client has one property per concept. Money is a decimal string so a code generator does not turn prices into binary floating point.

```json
{
  "id": "listing-id",
  "sellerId": "seller-id",
  "book": {
    "id": "book-id",
    "title": "Algorithms",
    "author": "Cormen",
    "isbn": "9780262046305"
  },
  "price": "24.00",
  "condition": "good",
  "quantity": 1,
  "status": "active"
}
```

The legacy listing routes keep the field names they return today (`listingId` versus `id`, `price` as a JSON number versus a string, `available` versus `quantity` versus `remaining`). The listing query service returns one domain listing. Each adapter chooses the document.

### 6.4 One error document on `/v2`

`/v2` errors use problem details (`application/problem+json`):

```json
{
  "type": "https://api.bookbay.example/problems/out-of-stock",
  "title": "Listing unavailable",
  "status": 409,
  "detail": "Listing listing-id is no longer available",
  "code": "out_of_stock",
  "requestId": "request-id"
}
```

| Situation | HTTP status | `code` |
|---|---|---|
| Body fails schema validation | 422 | `validation_error` |
| Malformed cursor, or a cursor reused under a different filter or sort | 400 | `invalid_cursor` |
| Unknown sort field or unknown `order` | 400 | `invalid_sort` |
| Unknown query parameter | 400 | `invalid_query` |
| `POST /v2/orders` without `Idempotency-Key` | 400 | `idempotency_key_required` |
| Missing or bad bearer token | 401 | `unauthorized` |
| Authenticated caller fails the role or ownership rule | 403 | `forbidden` |
| Unknown id, including an unknown book on listing create | 404 | `not_found` |
| Idempotency key reused with a different body | 409 | `idempotency_conflict` |
| Another request holds the same key in progress | 409 | `request_in_progress` |
| Listing cannot satisfy the quantity | 409 | `out_of_stock` |
| Order or refund state does not allow the action | 409 | `invalid_state` |
| Unexpected failure | 500 | `internal_error` |

The 500 document carries `requestId` and a stable title. It does not carry exception text, SQL, or a stack trace. `requestId` is the existing `x-request-id` value.

Domain errors are raised by services as typed values (`code` plus message). A pure error mapper is the only place that turns those values into problem details. The legacy `createOrder` adapter uses a second pure function that renders today’s helper body for the same domain error. One rule, two documents. Both functions are free of I/O (FR-8).

### 6.5 Frozen OpenAPI document

The partner document is the OpenAPI description of `/v2` only. Legacy routes are omitted. Publishing them would freeze the inconsistent shapes FR-1 is deliberately leaving behind, and the document would not be accurate.

| Contract element | Freeze rule |
|---|---|
| Document version | `2.0.0` at publication. A breaking change is `3.0.0` under `/v3`. |
| `operationId` | The identifiers in §6.1. They are never renamed, reused, or removed. |
| Schema names | `User`, `Address`, `Listing`, `BookSummary`, `Order`, `OrderItem`, `Payment`, `Cancellation`, `Refund`, `Collection`, `Problem`. |
| Requests | `additionalProperties` is false. Unknown fields fail validation with `validation_error`. |
| Responses | Every operation declares its success schema and a problem-details response for each status in §6.4 that it can return. |
| Money | Decimal string in every schema. |
| Additive change | A new optional response field or a new optional filter may ship as `2.1.0` without a path change. Required fields, status codes, and `operationId`s stay. |

`Collection` is generic over the item schema. `Problem.code` is a closed set of the codes in §6.4 so a generated client can branch on it.

### 6.6 Order and refund transitions

The states already stored on orders are `created`, `payment_failed`, `paid`, `shipped`, `delivered`, `cancelled`, and `refunded`. No handler in the current process sets `shipped`, `delivered`, or `payment_failed`. Cancel and pay already branch on them, so `OrderPolicy` treats them as real states. Fulfillment outside these routes is assumed to be what sets `shipped` and `delivered`.

`OrderPolicy` is a pure function of `(role, action, order state, refund state)`. Services call it before they write. `/v2` maps a refusal to 409 `invalid_state` or 403 `forbidden`.

| From | Action | To | Who may do it |
|---|---|---|---|
| — | Create order | `created` | An authenticated buyer, using an address they own and listings that are active. Seller, administrator, and support use the same rule when they buy. |
| `created`, `payment_failed` | Pay | `paid`, payment `captured` | The order’s buyer. An administrator does not pay someone else’s order. |
| `created`, `payment_failed`, `paid` | Cancel | `cancelled`, stock restored | The buyer, an administrator, or support. |
| `shipped`, `delivered`, `refunded` | Cancel | refused | Nobody. |
| `cancelled` | Cancel again | replay the stored cancellation | The same callers as cancel. |
| `paid`, `delivered`, `cancelled` | Request refund | refund `requested`. The order status stays as it is. | The buyer. |
| Any other order state | Request refund | refused | Nobody. |
| refund `requested` | Approve | refund `approved`, order `refunded`, captured payment `refunded` | Administrator or support. |
| refund `requested` | Reject | refund `rejected`. The order status stays. | Administrator or support. |
| Any other refund state | Approve or reject | refused | Nobody. |

A second pay of an order that is already `paid` replays the captured payment for the same idempotency key and does not insert another payment. A different key on an already paid order is 409 `invalid_state`.

Legacy routes keep the status codes and bodies they return today when a transition is illegal, including HTTP 200 error documents. `POST /createOrder` is the legacy route whose outcome changes, and only for the duplicate attempt (FR-5). Legacy reject currently overwrites a refund to `rejected` from any state and returns HTTP 200. That response stays on `POST /refunds/{id}/reject`. The strict table above is the `/v2` rule.

### 6.7 Authorization

Roles already stored on the user are `buyer` (the default), `seller`, `admin`, and `support`. FR-7 names buyer, seller, and administrator. Support stays because current order, cancellation, and refund rules already treat support as an operations role beside `admin`. Dropping it would change who can cancel and who can approve a refund.

| Action | buyer | seller | admin | support |
|---|---|---|---|---|
| Register, then read and update self | Own account | Own account | Own account | Own account |
| Addresses | Owner | Owner | Owner | Owner |
| Create a listing | No | Yes | Yes | No |
| Update or delete a listing | No | Owner only | Yes | No |
| List and get listings | Public for the filtered set. Default filter is `active`. | Same | Same | Same |
| Create an order | Own address | Own address | Own address | Own address |
| Get or list orders | Own orders | Own orders | Any, optional `buyerId` | Any, optional `buyerId` |
| Pay | Own order | Own order | Own order only | Own order only |
| Cancel, read cancellation | Own order | Own order | Any | Any |
| Request a refund | Own order | Own order | Own order only | Own order only |
| Read or list refunds | Own refunds | Own refunds | Any | Any |
| Approve or reject a refund | No | No | Yes | Yes |

A failed ownership check on a read that today returns 404 for a hidden order stays 404 on legacy. On `/v2`, reading another buyer’s order is 403 `forbidden` when the caller is authenticated and the id exists, and 404 `not_found` when the id does not exist. Administrators and support pass the ownership check.

## 7. Checkout Low-Level Design

### 7.1 Sequence

```mermaid
sequenceDiagram
    participant Client
    participant Adapter as Router adapter
    participant Svc as CheckoutService
    participant DB as PostgreSQL
    participant Note as NotificationPort

    Client->>Adapter: POST checkout
    Adapter->>Svc: cart, address, user, optional idempotency key
    Svc->>DB: BEGIN
    alt Partner key already completed, same body
        Svc->>DB: load stored response
        Svc->>DB: COMMIT
        Adapter-->>Client: replay status and body
    else New attempt
        Svc->>DB: lock cart and listing rows
        Svc->>DB: lookup checkout_key
        alt Order already exists
            Svc->>DB: store replay, COMMIT
            Adapter-->>Client: original order
        else First order
            Svc->>DB: insert order, decrement stock where quantity is sufficient
            Svc->>DB: store response, COMMIT
            Svc->>Note: after commit
            Adapter-->>Client: new order
        end
    end
```

### 7.2 Transaction

The service performs the following inside one database transaction.

1. If an `Idempotency-Key` is present, insert an in-progress idempotency row for `(user, key, method, path template)`, or lock the row that is already there.
   - Completed and the request hash matches: return the stored status and body. Do not change stock.
   - Completed and the hash differs: return 409 `idempotency_conflict`. Do not change stock.
   - In progress on another transaction: return 409 `request_in_progress`. The client retries with the same key.
2. Lock the cart row for this user. Lock the listing rows for the cart items, in listing-id order, so two checkouts cannot deadlock by taking locks in opposite orders.
3. Load the address and require that it belongs to the user.
4. Look up `checkout_key`. If an order exists, build the response from that order, mark the idempotency row completed when one exists, and commit.
5. Reject an empty cart before any insert.
6. Insert the order with `checkout_key` set. Insert order items. Decrement each listing with a conditional update: quantity changes only when `quantity >= requested`. A zero row count is `out_of_stock`; the transaction rolls back, including the order insert.
7. Mark the idempotency row completed with the response status and body.
8. Commit.
9. After commit, call `NotificationPort` with the user id and order id. The port enqueues the existing confirmation callback. If the port fails, the order remains.

A unique violation on `checkout_key` means another transaction won the race between the lookup and the insert. The service rolls back its own insert, reads the winning order, and returns that order. The client still sees one order.

A unique violation on the idempotency key is the same pattern: read the winner and replay it when the hash matches.

### 7.3 What a retry is

| Client situation | Result |
|---|---|
| Mobile timed out, retries `POST /createOrder` with the same cart version | Original order, HTTP 200, legacy JSON, stock unchanged |
| Mobile edits the cart, then checks out | New cart version, new `checkout_key`, new order |
| Partner retries with the same `Idempotency-Key` and body within 7 days | Stored status and body, stock unchanged |
| Partner reuses the key with a different cart or address | 409 `idempotency_conflict` |
| Partner retries after the idempotency row has expired, cart version unchanged | `checkout_key` still finds the original order |
| Two requests overlap on the first attempt | One commit wins the unique key; the other returns that order |

### 7.4 Legacy success document

The adapter, not the service, builds:

```json
{
  "orderId": "order-id",
  "cartId": "cart-id",
  "cartVersion": 3,
  "status": "created",
  "total": 24.0,
  "createdAt": "2026-12-02T12:00:00+00:00"
}
```

`/v2` returns `total` as a decimal string (`"24.00"`) inside the `Order` schema, along with `id`, `status`, `createdAt`, and `items`. `cartId` and `cartVersion` are present for an order that started from a mobile cart and null for an order created from `items[]`. The service carries `total` as a decimal. Each adapter formats it.

### 7.5 Payment, cancellation, and refunds

On `/v2`, payment, cancellation, and refund approval call `OrderPolicy` and then write in one transaction. Payment also takes the unique “one captured payment for this order” constraint. Cancellation restores listing quantity under the same listing locks as checkout. Approval sets the refund, the order, and the captured payment together. Notification runs after commit.

`POST /order/{id}/pay`, `POST /order/{id}/cancelOrder`, and the legacy refund routes keep their current status codes and bodies (FR-1). FR-5 names order creation, so those routes are not retargeted onto the strict policy. A sequential legacy pay of an already paid order still returns today’s HTTP 200 error object.

## 8. Dependency Boundaries and Test Seams

FR-8 requires four layers to be unit-tested with no database and no network. Each layer takes plain values and returns plain values.

```mermaid
flowchart TB
    validation["Validation<br/>request schemas"]
    serialization["Serialization<br/>response schemas"]
    service["Services and OrderPolicy<br/>in-memory ports"]
    mapping["Error mapper<br/>pure function"]
    validation --> service
    serialization --> service
    service --> mapping
```

| Layer | Input | Proves, without a socket or a database |
|---|---|---|
| Validation | A request model | A listing price of `"24.00"` is accepted. A JSON number is rejected. `limit` above 100 is rejected. An unknown address field is rejected. |
| Serialization | A domain value | `Listing`, `Order`, `Refund`, and `Collection` emit the frozen field names. `total` is a decimal string. `model_dump` matches the schema the OpenAPI document publishes. |
| Service and policy | Fake repositories, a fake idempotency store, a recording notification port | The first checkout stores one order and notifies once. A replay stores nothing and notifies nothing. A mismatched idempotency hash returns `idempotency_conflict`. `OrderPolicy` refuses cancel from `shipped` and allows approve only from refund `requested` for `admin` or `support`. |
| Error mapping | A domain error and a request id | `/v2` mapping returns the status and `code` from §6.4. Legacy `createOrder` mapping returns today’s helper body for an empty cart and a bad address. |

The service interface accepts user id, address id, line items or a cart snapshot, and an idempotency key, and returns an order result or a domain error. It does not accept a request object, a session, or a background-task handle.

The fake order store enforces a unique `checkout_key` in memory, which is what the service test needs. A later database check can prove the unique index and the row locks. That check is outside FR-8. The four layers above do not open one.

## 9. Persistence Model

Existing tables stay. Two additions support the design.

### 9.1 `orders.checkout_key`

| Column | Rule |
|---|---|
| `checkout_key` | Nullable text. Legacy checkouts set `userId:cartId:cartVersion`. Partner checkouts set `userId:idem:{idempotencyKey}`. |
| Unique index | Unique where the value is present. Multiple historical nulls are allowed. |

The key includes the user id even though `cart_id` already belongs to one user. The identity then matches the incident report (user, cart, and version) and stays correct if a cart id were ever copied across accounts by a defect.

### 9.2 `idempotency_records`

| Column | Rule |
|---|---|
| `id` | Primary key |
| `user_id` | The authenticated caller. Keys are not global. |
| `idempotency_key` | The client header value. |
| `method`, `path_template` | Together with the user and key, the uniqueness scope. `POST /v2/orders` and `POST /v2/orders/{id}/payments` can reuse a key string safely. |
| `request_hash` | Hash of the canonical request body. |
| `state` | `in_progress` or `completed`. |
| `response_status`, `response_body` | Stored when completed. Replayed verbatim. |
| `resource_id` | Order id, payment id, or cancellation id, when one was created. |
| `created_at`, `expires_at` | `expires_at` is at least seven days after `created_at`. |

Unique `(user_id, idempotency_key, method, path_template)`.

Expired rows may be deleted by a daily task inside the same process. The order, payment, and refund rows are not deleted with them. After expiry, `checkout_key` is still the backstop for checkout. Seven-day replay is an HTTP convenience for the partner. The “one order per cart version” rule does not expire.

### 9.3 Stock update

The stock write is conditional on the locked row: set `quantity = quantity - :requested` only where `quantity >= :requested`. When quantity reaches zero, status becomes `sold`, in the same statement or the same transaction. Cancel adds quantity back while holding the same lock and sets status to `active`.

### 9.4 Indexes already present

Users are looked up by email and primary key. Listings are filtered by status and joined by book and seller. Orders are listed by `created_at`. The new unique indexes are the only structural additions required for correctness. A trigram index on book title is a physical option if partner search later misses the 250 ms read budget. It is still PostgreSQL, and it is not required to freeze the contract.

## 10. Migration

| Step | What ships | What clients observe |
|---|---|---|
| 1 | `checkout_key` column and unique index. `idempotency_records` table. No route change. | Nothing. Historical orders stay valid with a null key. |
| 2 | `CheckoutService` plus the legacy adapter on `POST /createOrder`. | First checkout looks the same. A retry returns the original order. |
| 3 | `/v2` users, listings, orders, cancellations, and refunds, with the collection convention and problem details. | Partner can generate a client. Mobile does not call `/v2`. |
| 4 | Freeze OpenAPI `2.0.0` for `/v2`, including `operationId`s and schema names. | Partner contract is fixed for the quarter. |
| 5 | Six months of dual running. Legacy routes stay mounted. | Installed app keeps working. |
| 6 | After the window, a later release may remove legacy routes. | Out of scope for this design. |

Steps 1 and 2 are independently deployable. If step 2 fails, step 1 has not changed a response. Step 3 can follow as soon as the service exists, because `/v2` does not replace a mobile path.

## 11. Scale

The deployment stays one FastAPI application and one PostgreSQL primary.

| Load | Implication for this design |
|---|---|
| About 1,500 requests per minute average, 4,500 at peak | About 60 reads and 15 writes per second at the peak mix. A single primary handles the checkout transaction, which is a few primary-key locks and one insert. |
| About 9,000 order attempts and 8,600 commits per day | The idempotency table grows by attempts, not by a new platform. Expired rows are deleted after seven days. |
| Read p95 under 250 ms | `/v2` reads are primary-key fetches or a cursor seek on the sort field plus `id`. They do not use offset. They do not count the full table. |
| Order-create p95 under 700 ms | The transaction excludes notification I/O. The mobile client’s three-second timeout still has room when the commit itself is slow. |
| Orders and refunds kept 7 years | No TTL on those tables. Idempotency replay state is the only short-lived write. |
| API logs kept 30 days | `x-request-id` remains the correlation id inside problem details and request logs. |

`q` is part of the listing filter convention from the first freeze, so the partner does not learn a second search API later. The repository may add a PostgreSQL trigram index if that filter misses the 250 ms budget. The index does not change the query parameters or the listing schema. Legacy `GET /search` keeps offset pagination and its history write.

## 12. Assumptions

- The partner can send `Idempotency-Key` and can store an order id from either 201 or a replayed 200.
- The installed mobile app retries `POST /createOrder` with the same body and treats HTTP 200 as success. It does not depend on a new id for a retry of an unchanged cart.
- A cart mutation continues to increment `cart.version` before any checkout of the edited cart.
- PostgreSQL remains the system of record. An idempotency cache in another product is out of budget and is unnecessary at this write rate.
- “Unchanged” for mobile means paths, success documents, and legacy error documents. It includes the new guarantee that a retry does not create a second order.
- The two historically duplicated orders are retained. They are not deleted to make a not-null unique constraint fit.
- Token issuance (`/oauth/token` is named by the bearer scheme and is not implemented here) stays out of scope. `/v2` uses the same bearer token the mobile app already presents.
- Buyer, seller, administrator, and the existing support role keep the permissions in §6.7. Support is documented because current cancellation and refund rules already grant it. Legacy handlers keep their current checks so a 200-versus-403 difference on an old route does not move.
- `shipped` and `delivered` remain legal order states even though these handlers never write them. Cancel already refuses both.
- Notification delivery may be lost if the process stops after commit and before the background task runs. That matches today’s behavior. A transactional outbox would be a second write in the checkout transaction and is not required for the idempotency objective. It can be added later behind `NotificationPort` without changing either HTTP contract.

## 13. Glossary

- **Idempotency key** — A client-supplied token that lets the server recognize retries of the same unsafe operation and replay its result.
- **Checkout key** — The server-derived identity stored on the order. Legacy form: `userId:cartId:cartVersion`. Partner form: `userId:idem:{idempotencyKey}`. A second insert with the same key cannot commit.
- **Problem details** — A standardized JSON error shape that separates stable machine-readable fields from human-readable explanation.
- **Cursor pagination** — Pagination that resumes after an opaque position in a stable ordering instead of using a numeric row offset.
- **Repository interface** — An application-facing abstraction for loading and saving domain data without exposing ORM or storage details.
- **Compatibility adapter** — A boundary that translates a legacy request or response contract to a newer internal service without breaking existing clients.
- **Frozen contract** — A `/v2` document that accepts additive fields and waits for a new path version before any breaking change.
