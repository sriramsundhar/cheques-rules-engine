# HTTP API Contract

JSON over HTTP, except the file upload. Every route except `/ui/**` needs a bearer token with a `role` claim and a
`sub` claim. Amounts are integers in cents. Dates are `YYYY-MM-DD`. Request and response
records belong to the endpoints, not to the domain.

Roles: `OP` operator, `SU` supervisor, `RA` rule-administrator, `SS` sending-system,
`CS` capture-system, which may only send files.
**Undecided** means no role is allowed until security decides (see the Decisions Log).

## Files (`FileEndpoint`)

| Method and path | Roles | Body | Result |
|-----------------|-------|------|--------|
| `POST /files` | CS | the X9 file as `application/octet-stream` | 202 accepted with fileId and counts; 200 already received; 400 rejected with reasons; 409 identity reused with other content |
| `GET /files?status=&pageToken=` | OP SU RA | | page of received files |
| `GET /files/{fileId}` | OP SU RA, and CS for its own files | | attempts, reasons, cash letters, batches, counts |
| `GET /files/{fileId}/exceptions?pageToken=` | OP SU RA | | items not taken in, with reasons |

The request is read as a stream. 202 means the file passed its checks; items are taken in
afterwards. No route returns a file or an image.

## Items (`ItemEndpoint`)

| Method and path | Roles | Body | Result |
|-----------------|-------|------|--------|
| `GET /items?outcome=&pageToken=` | OP SU RA | | page of summaries |
| `GET /items/{itemId}` | OP SU RA | | item, origin, state, method, decisions with reasons and sections |
| `POST /items/{itemId}/flags` | OP SU | flag, reason | new decision |
| `POST /items/{itemId}/corrections` | OP SU | changed fields, removed flags, reason | new decision; 409 when its group is closed |
| `POST /items/{itemId}/flag-confirmations` | OP SU | flag, reason | not eligible decision |
| `PUT /items/{itemId}/dispute` | Undecided | reason | new decision |
| `DELETE /items/{itemId}/dispute` | Undecided | reason | new decision |
| `PUT /items/{itemId}/preparation` | Undecided | steps done | item |
| `PUT /items/{itemId}/image-quality` | Undecided | quality results, no image | item |

No route creates an item, sets an outcome (FR-036) or changes the method of one item. A
missing reason is a 400. A dispute may name an item that has not arrived yet.

Decision: outcome, reasons (`code`, `section`, `explanation`), sectionsChecked, exceptionUsed,
recheckOn, method, ruleVersionId, decidedAt.

## Exchange groups (`ExchangeGroupEndpoint`)

| Method and path | Roles | Body | Result |
|-----------------|-------|------|--------|
| `GET /groups?status=&pageToken=` | OP SU RA | | page of group summaries |
| `GET /groups/{groupId}` | OP SU RA | | header, keys, totals, flags, history |
| `GET /groups/{groupId}/items?after=` | OP SU RA | | up to 500 entries in order |
| `POST /groups/{groupId}/reopen` | SU | reason | group; 409 unless closed |
| `DELETE /groups/{groupId}/items/{itemId}` | SU | reason | group; 409 unless reopened |
| `POST /groups/{groupId}/close` | SU | | 202; 409 unless reopened |
| `POST /groups/{groupId}/exchanged` | OP SU SS | acknowledgeFlag | group; 409 with the flags when a person has not acknowledged them |
| `GET /clearing-logs?receiver=&cycle=` | OP SU | | bundles, totals, processing date, delivering Direct Clearer |

The word for paper classes is `sortingStream`. The word for the identifier on an image
settlement entry is `settlementStream` (FR-038). This release has no settlement entries.

## Rule versions (`RuleVersionEndpoint`)

| Method and path | Roles | Result |
|-----------------|-------|--------|
| `GET /rule-versions` | OP SU RA | versions and the one in force |
| `POST /rule-versions` | RA | 201; 400 date not in the future; 409 date already used |

## Reference data (`ReferenceDataEndpoint`)

| Method and path | Roles (proposed) |
|-----------------|------------------|
| `PUT /reference/members` | RA |
| `PUT /reference/routing`, including receiver paper or image settings | RA |
| `PUT /reference/calendar` | RA |
| `GET /reference/{members, routing, calendar}` | OP SU RA |

## Operations screen (`UiEndpoint`)

`GET /ui/**` serves the screen. It follows mock M-CLR-1: tabs for items, needs review and
groups.

## Errors

400 invalid request, 401 no valid token, 403 role not allowed, 404 unknown id, 409 not allowed
in the current state. The body is a short message in plain words with no rule text (FR-039).
