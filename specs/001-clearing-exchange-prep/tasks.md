---
description: "Task list for cheque clearing eligibility and exchange preparation"
---

# Tasks: Cheque Clearing Eligibility and Exchange Preparation

**Input**: Design documents from `specs/001-clearing-exchange-prep/`
**Prerequisites**: plan.md, spec.md, research.md, data-model.md, contracts/, quickstart.md

**Tests**: included. The constitution requires them and the plan names an acceptance test for each delivery phase. Write each story's tests first and see them fail.

**Groups and delivery phases**: the headings below are task groups. `[Ph<n>]` names the delivery phase in plan.md that the task delivers.

**Rules for every task**: use synthetic data only. Never copy rule text. Never store or log image bytes or a received file. Domain classes have no Akka imports except `@TypeName`. Endpoints own their request and response records and declare `@Acl` and `@JWT`. Read the matching page under `akka-context/sdk/` before writing a component type for the first time.

**Gates**: a group that names a gate must not start until a person has seen what the gate lists.

---

## Group 1: Setup

**Purpose**: configuration, clock, caller identity and test helpers.

- [ ] T001 [Ph1] [model: sonnet] [effort: medium] Add configuration for the business time zone (default `America/Toronto`), the delivering Direct Clearer name, the unqualified-with-encoded bank setting (off) and the intake chunk size (250) in src/main/resources/application.conf
- [ ] T002 [P] [Ph1] [model: sonnet] [effort: medium] Create `ClearingSettings`, a record read from that configuration, in src/main/java/com/example/application/ClearingSettings.java
- [ ] T003 [Ph1] [model: sonnet] [effort: medium] Create `Bootstrap implements ServiceSetup` that provides a `java.time.Clock` in the business time zone and `ClearingSettings` through a `DependencyProvider`, in src/main/java/com/example/application/Bootstrap.java
- [ ] T004 [P] [Ph1] [model: sonnet] [effort: medium] Create a settable test clock for integration tests in src/test/java/com/example/MutableClock.java
- [ ] T005 [P] [Ph1] [model: sonnet] [effort: medium] Create `Caller`, which reads the `sub` and `role` claims from the request context, and the role constants `operator`, `supervisor`, `rule-administrator`, `sending-system`, `capture-system`, in src/main/java/com/example/api/Caller.java
- [ ] T006 [P] [Ph1] Create a test helper that builds unsigned bearer tokens with issuer `clearing-dev`, a subject and a role, in src/test/java/com/example/api/TestTokens.java

---

## Group 2: Foundational (the two risk proofs)

**Purpose**: prove the two riskiest assumptions before anything depends on them. User Story 6 needs the upload proof. User Stories 3 and 4 need the group proof. The two proofs can run at the same time.

### Large file upload proof (plan Phase 1)

- [ ] T007 [Ph1] [model: opus] [effort: high] Write the record framing reader: 4-byte length, two-character record type, EBCDIC (Cp037) or ASCII, reading from an `InputStream`, and skipping the image bytes of type 52 records without buffering them, in src/main/java/com/example/domain/x9/X9RecordReader.java
- [ ] T008 [P] [Ph1] Unit test the framing reader for both encodings, a cut-off record, a bad length and skipped image bytes in src/test/java/com/example/domain/x9/X9RecordReaderTest.java
- [ ] T009 [P] [Ph1] Create a generator of synthetic X9 files (file header, cash letters, batches, item and image records, user records, controls) with a chosen item count and image size, using made-up institution numbers, in src/test/java/com/example/SyntheticX9Files.java
- [ ] T010 [Ph1] [model: sonnet] [effort: medium] Add a temporary `POST /proof/upload` route that takes `HttpRequest`, lifts the request size limit, reads the body through `StreamConverters.asInputStream()` with an injected `Materializer`, counts records and returns the count (see "Low level requests" in akka-context/sdk/http-endpoints.html.md), in src/main/java/com/example/api/UploadProofEndpoint.java
- [ ] T011 [Ph1] Write `LargeFileUploadIntegrationTest`: stream a 1 GB synthetic file, check the record count, with the test JVM heap capped at 512 MB, and also run 100 MB, in src/test/java/com/example/api/LargeFileUploadIntegrationTest.java
- [ ] T012 [Ph1] Record upload time, memory use and every size or time limit found (with the setting that changes it) under R12 in specs/001-clearing-exchange-prep/research.md. Ask the user before any deployment. If large files cannot be received, record the fallback in the Decisions Log of specs/001-clearing-exchange-prep/plan.md and stop for review

### Group capacity proof (plan Phase 2)

- [ ] T013 [P] [Ph2] [model: opus] [effort: high] Create the group domain model (status `OPEN`, `CLOSING`, `CLOSED`, `EXCHANGED`, `DISCARDED`; ordered entries of item id and cents; count and total; `add`, `beginClose`, `completeClose`) and its events, per data-model.md, in src/main/java/com/example/domain/exchange/ExchangeGroup.java and src/main/java/com/example/domain/exchange/ExchangeGroupEvent.java
- [ ] T014 [Ph2] [model: sonnet] [effort: medium] Implement `ExchangeGroupEntity` with idempotent `add` (replies added, already present or not open; starts closing at maxItems), `beginClose`, `completeClose` and a read-only paged entries query of 500, in src/main/java/com/example/application/ExchangeGroupEntity.java
- [ ] T015 [P] [Ph2] Unit test add, the full-group transition, refusal while closing, idempotent repeats and order in src/test/java/com/example/application/ExchangeGroupEntityTest.java
- [ ] T016 [Ph2] Write `ExchangeGroupCapacityIntegrationTest`: add 40,000 items, check the 40,001st is refused, page all back in order, assert serialized state under 5 MB, and print add latency, reload time and a 40,000-call verification time, in src/test/java/com/example/application/ExchangeGroupCapacityIntegrationTest.java
- [ ] T017 [Ph2] Set `akka.javasdk.event-sourced-entity.snapshot-every` from the measurement in src/main/resources/application.conf, and record the figures under R1 in specs/001-clearing-exchange-prep/research.md. If the targets fail, stop and bring the segment design to review

**Checkpoint**: both proofs have recorded measurements, and the architect has chosen how files are sent and how groups are stored.

---

## Group 3: User Story 1 - Decide whether an item may be exchanged (P1) MVP

**Goal**: given item data, record an outcome, reasons, sections, method and rule version.

**Independent Test**: run the synthetic set and read items back; every outcome and section matches.

**Gate**: Phase 1 measurements seen by the architect, and data-model.md with its check table seen by the product owner and compliance.

### Tests for User Story 1

- [ ] T018 [P] [Ph3] [US1] Write a failing `EligibilityRulesTest` for every row of the check table in data-model.md, including exactly CAD 25,000,000.00 and one cent over, each inter-member exception, each membership exception, post-dated and no-day dates, missing data, outcome precedence and the exchange method rule, in src/test/java/com/example/domain/eligibility/EligibilityRulesTest.java
- [ ] T019 [P] [Ph3] [US1] Create the synthetic eligibility set, one case per check, exception and boundary with expected outcome, sections and method, in src/test/resources/synthetic/eligibility-cases.json
- [ ] T020 [P] [Ph3] [US1] Write a failing `SyntheticEligibilityTest` that runs that set and checks every decision has outcome, sections, time and rule version (SC-001, SC-002), in src/test/java/com/example/domain/eligibility/SyntheticEligibilityTest.java

### Implementation for User Story 1

- [ ] T021 [P] [Ph3] [US1] [model: opus] [effort: high] Create the item records and enums (kind, date with optional day, flags, preparation steps, image quality, origin, assignment) per data-model.md in src/main/java/com/example/domain/item/Item.java, src/main/java/com/example/domain/item/ItemKind.java, src/main/java/com/example/domain/item/ItemDate.java and src/main/java/com/example/domain/item/ItemId.java (at most 36 characters)
- [ ] T022 [P] [Ph3] [US1] [model: sonnet] [effort: medium] Create `RuleVersion` with every setting listed in data-model.md and the built-in baseline, in src/main/java/com/example/domain/rules/RuleVersion.java
- [ ] T023 [P] [Ph3] [US1] [model: sonnet] [effort: medium] Create reference data records (members and listed exceptions with a loaded flag; routes per drawee; receiver paper or image setting; combination agreements; holidays; cut-off times) in src/main/java/com/example/domain/reference/MemberDirectory.java, src/main/java/com/example/domain/reference/ExchangeRouting.java and src/main/java/com/example/domain/reference/BusinessCalendar.java
- [ ] T024 [Ph3] [US1] [model: sonnet] [effort: medium] Implement first-business-day calculation over weekends and holidays in src/main/java/com/example/domain/reference/BusinessDays.java, with tests in src/test/java/com/example/domain/reference/BusinessDaysTest.java
- [ ] T025 [Ph3] [US1] [model: opus] [effort: high] Create `EligibilityDecision`, outcomes, and reason codes each with its A1 or A10 section and an explanation in our own words (never rule text, FR-039), in src/main/java/com/example/domain/eligibility/EligibilityDecision.java and src/main/java/com/example/domain/eligibility/Reason.java
- [ ] T026 [Ph3] [US1] [model: opus] [effort: high] Implement the pure checks and precedence (not eligible, needs review, waiting, eligible), recheck date, sections checked and exception used, in src/main/java/com/example/domain/eligibility/EligibilityRules.java with src/main/java/com/example/domain/eligibility/EligibilityContext.java
- [ ] T027 [Ph3] [US1] [model: sonnet] [effort: medium] Implement the exchange method rule: receiver setting, always paper for the kinds barred from images (A10 s.8b), empty with `NO_SETTING` or `NO_ROUTE`, in src/main/java/com/example/domain/eligibility/ExchangeMethodRule.java
- [ ] T028 [Ph3] [US1] [model: opus] [effort: high] Define the item events with `@TypeName` per data-model.md, with actor, reason and time on manual ones, in src/main/java/com/example/domain/item/ItemEvent.java
- [ ] T029 [Ph3] [US1] [model: sonnet] [effort: medium] Implement `ItemEntity`: `takeIn(data, context)` (idempotent; same data returns the existing decision, different data is reported and changes nothing), `recheck(context)` (records a decision only when it differs), and a read-only `get`; dispute may be recorded before the item arrives, in src/main/java/com/example/application/ItemEntity.java
- [ ] T030 [Ph3] [US1] Write `ItemEntityTest` for User Story 1 scenarios 1 to 12 and repeats in src/test/java/com/example/application/ItemEntityTest.java
- [ ] T031 [P] [Ph3] [US1] [model: sonnet] [effort: medium] Implement `MemberDirectoryEntity`, `ExchangeRoutingEntity` and `BusinessCalendarEntity` (one instance each) with tests, in src/main/java/com/example/application/MemberDirectoryEntity.java, src/main/java/com/example/application/ExchangeRoutingEntity.java, src/main/java/com/example/application/BusinessCalendarEntity.java and src/test/java/com/example/application/ReferenceDataEntitiesTest.java
- [ ] T032 [Ph3] [US1] [model: sonnet] [effort: medium] Implement `EligibilityContextLoader`, which reads the reference entities and the baseline rule version, in src/main/java/com/example/application/EligibilityContextLoader.java
- [ ] T033 [P] [Ph3] [US1] [model: sonnet] [effort: medium] Implement `ItemsView` with queries by outcome, all, unexchanged and unexchanged by drawee, paged, in src/main/java/com/example/application/ItemsView.java, with a test in src/test/java/com/example/application/ItemsViewIntegrationTest.java
- [ ] T034 [Ph3] [US1] [model: sonnet] [effort: medium] Implement `ReferenceDataEndpoint` (`PUT` and `GET /reference/members|routing|calendar`; writes allowed to `rule-administrator`, reads to operator, supervisor, rule-administrator; `@JWT`) with its own records, in src/main/java/com/example/api/ReferenceDataEndpoint.java
- [ ] T035 [Ph3] [US1] [model: sonnet] [effort: medium] Implement `ItemEndpoint` reads `GET /items` and `GET /items/{itemId}` per contracts/http-api.md with its own response records, in src/main/java/com/example/api/ItemEndpoint.java
- [ ] T036 [Ph3] [US1] Write `ItemEndpointIntegrationTest` for the read routes, role refusals and reasons with sections, in src/test/java/com/example/api/ItemEndpointIntegrationTest.java
- [ ] T037 [Ph3] [US1] [model: opus] [effort: high] Review every check against the spec requirements FR-004 to FR-016 and its findings, and list any reading that compliance must confirm, in specs/001-clearing-exchange-prep/checklists/rule-readings.md

**Checkpoint**: decisions work without any file.

---

## Group 4: User Story 6 - Take in an X9 file (P1)

**Goal**: a file sent by the capture system becomes checked items, or is rejected whole.

**Independent Test**: send synthetic files that are sound, wrong in each way and repeated, and check what is taken in and reported.

**Gate**: the layout of the bank's added records and a synthetic sample file, from the item capture system owner. The plan holds this whole group until then.

### Tests for User Story 6

- [ ] T038 [P] [Ph4] [US6] Extend the synthetic generator to produce each rejection case in contracts/x9-input.md, a repeated item, a non-CAD item and missing added data, in src/test/java/com/example/SyntheticX9Files.java
- [ ] T039 [P] [Ph4] [US6] Write a failing `X9FileValidatorTest` covering every rejection code in contracts/x9-input.md, in src/test/java/com/example/domain/x9/X9FileValidatorTest.java

### Implementation for User Story 6

- [ ] T040 [Ph4] [US6] [model: opus] [effort: high] Compare the bank's added record layout and sample file with contracts/x9-input.md, update that contract, and record field positions for every record read, in specs/001-clearing-exchange-prep/contracts/x9-input.md (needs the Phase 4 gate)
- [ ] T041 [Ph4] [US6] [model: opus] [effort: high] Create the parsed record types and `FileIdentity` (sending institution, creation date, time, modifier) and the item id built from sending institution, business date and sequence number, in src/main/java/com/example/domain/x9/X9Records.java and src/main/java/com/example/domain/x9/FileIdentity.java
- [ ] T042 [P] [Ph4] [US6] [model: sonnet] [effort: high] Implement the added record reader as one replaceable class that yields item date, kind, currency, flags, preparation steps and image results, leaving unreadable values empty, in src/main/java/com/example/domain/x9/AddedRecordLayout.java
- [ ] T043 [Ph4] [US6] [model: sonnet] [effort: high] Implement the streaming parser that turns records into item data with file, cash letter and batch, records front and back image presence, and never keeps image bytes, in src/main/java/com/example/domain/x9/X9FileParser.java
- [ ] T044 [Ph4] [US6] [model: sonnet] [effort: high] Implement order, completeness, unsupported content, item identification and batch, cash letter and file total checks, keeping at most 100 reasons with record number, cash letter and batch, in src/main/java/com/example/domain/x9/X9FileValidator.java
- [ ] T045 [Ph4] [US6] [model: opus] [effort: high] Create the received file state and events (`RECEIVING`, `REJECTED`, `ABANDONED`, `ACCEPTED`, `COMPLETED`; attempts; content hash) per data-model.md in src/main/java/com/example/domain/intake/ReceivedFile.java and src/main/java/com/example/domain/intake/ReceivedFileEvent.java
- [ ] T046 [Ph4] [US6] [model: sonnet] [effort: high] Implement `ReceivedFileEntity`: start attempt, accept once, reject, abandon, repeat (same hash), identity reused (different hash), item not taken in, chunk progress, complete, with tests, in src/main/java/com/example/application/ReceivedFileEntity.java and src/test/java/com/example/application/ReceivedFileEntityTest.java
- [ ] T047 [P] [Ph4] [US6] [model: sonnet] [effort: high] Implement `IntakeChunkEntity` (up to 250 parsed items, delete) with a test, in src/main/java/com/example/application/IntakeChunkEntity.java and src/test/java/com/example/application/IntakeChunkEntityTest.java
- [ ] T048 [Ph4] [US6] [model: sonnet] [effort: high] Implement `FileReceiver`: parse the stream, hash it, stage chunks, validate, then accept or reject and delete chunks; a header that cannot be read gets a generated id, in src/main/java/com/example/application/FileReceiver.java
- [ ] T049 [Ph4] [US6] [model: sonnet] [effort: high] Implement `IntakeExpiryTimedAction`, which abandons an unfinished attempt and deletes its chunks, and never errors on a finished one, in src/main/java/com/example/application/IntakeExpiryTimedAction.java
- [ ] T050 [Ph4] [US6] [model: sonnet] [effort: high] Implement `FileIntakeWorkflow`: per chunk, load context, take in each CAD item, report non-CAD and repeated items, record progress, delete the chunk; safe to repeat after a restart, in src/main/java/com/example/application/FileIntakeWorkflow.java
- [ ] T051 [Ph4] [US6] [model: sonnet] [effort: high] Implement `ReceivedFileConsumer`, which starts the workflow with the file id when a file is accepted, in src/main/java/com/example/application/ReceivedFileConsumer.java
- [ ] T052 [P] [Ph4] [US6] [model: sonnet] [effort: high] Implement `ReceivedFilesView` and `IntakeExceptionsView` in src/main/java/com/example/application/ReceivedFilesView.java and src/main/java/com/example/application/IntakeExceptionsView.java
- [ ] T053 [Ph4] [US6] [model: sonnet] [effort: high] Implement `FileEndpoint`: streamed `POST /files` for `capture-system` only (202, 200 already received, 400 with reasons, 409 identity reused), and the `GET /files` routes per contracts/http-api.md, applying the limits found in plan Phase 1, in src/main/java/com/example/api/FileEndpoint.java
- [ ] T054 [Ph4] [US6] [model: sonnet] [effort: high] Point `LargeFileUploadIntegrationTest` at `POST /files` and delete the proof route src/main/java/com/example/api/UploadProofEndpoint.java
- [ ] T055 [Ph4] [US6] Write `FileIntakeIntegrationTest`: User Story 6 scenarios 1 to 9, no item from any rejected file (SC-007), file, cash letter and batch on every item (SC-008), a restart during intake takes each item once, and no stored state holds image bytes, in src/test/java/com/example/api/FileIntakeIntegrationTest.java
- [ ] T056 [Ph4] [US6] [model: opus] [effort: high] Review totals, repeats, restarts, size limits and that no path stores or logs image bytes or the file, across src/main/java/com/example/domain/x9/, src/main/java/com/example/application/FileReceiver.java and src/main/java/com/example/application/FileIntakeWorkflow.java

**Checkpoint**: files in, decisions out. This is the first end-to-end demonstration.

---

## Group 5: User Story 2 - Change the rules on a set date (P2)

**Goal**: load a version ahead of time; check waiting items again on their day.

**Independent Test**: load a future version with a different limit and compare decisions before and after its date.

### Tests for User Story 2

- [ ] T057 [P] [Ph5] [US2] Write a failing `RuleVersionIntegrationTest`: a version loaded ahead applies on its date, the earlier decision is unchanged (SC-006), a past date and a duplicate date are refused, in src/test/java/com/example/api/RuleVersionIntegrationTest.java
- [ ] T058 [P] [Ph5] [US2] Write a failing `WaitingItemRecheckIntegrationTest` using the test clock: post-dated and no-day items get a new decision on their day, and a paper pre-authorized debit passes on 2028-11-30 and fails on 2028-12-01, in src/test/java/com/example/application/WaitingItemRecheckIntegrationTest.java

### Implementation for User Story 2

- [ ] T059 [Ph5] [US2] [model: sonnet] [effort: medium] Implement `RuleBookEntity` (one instance, `RuleVersionLoaded`; date after today and unused; version in force by date, else baseline) with a test, in src/main/java/com/example/domain/rules/RuleBook.java, src/main/java/com/example/application/RuleBookEntity.java and src/test/java/com/example/application/RuleBookEntityTest.java
- [ ] T060 [Ph5] [US2] [model: sonnet] [effort: medium] Make the context loader use the version in force from `RuleBookEntity` in src/main/java/com/example/application/EligibilityContextLoader.java
- [ ] T061 [Ph5] [US2] [model: sonnet] [effort: medium] Implement `RuleVersionEndpoint` (`GET`, and `POST` for `rule-administrator`) with its own records, in src/main/java/com/example/api/RuleVersionEndpoint.java
- [ ] T062 [P] [Ph5] [US2] [model: sonnet] [effort: medium] Implement `ItemRecheckTimedAction`: load context, recheck, schedule again while still waiting, never error, in src/main/java/com/example/application/ItemRecheckTimedAction.java
- [ ] T063 [Ph5] [US2] [model: sonnet] [effort: medium] Implement `RevalidationWorkflow`: page through unexchanged items from `ItemsView` (all, or for given drawees) and recheck each, in src/main/java/com/example/application/RevalidationWorkflow.java
- [ ] T064 [Ph5] [US2] [model: sonnet] [effort: medium] Implement `RuleVersionTimedAction`, which starts revalidation on a version's date, in src/main/java/com/example/application/RuleVersionTimedAction.java
- [ ] T065 [Ph5] [US2] [model: sonnet] [effort: medium] Implement `RecheckScheduleConsumer`: set a timer for each waiting decision and each loaded rule version, in src/main/java/com/example/application/RecheckScheduleConsumer.java
- [ ] T066 [Ph5] [US2] [model: sonnet] [effort: medium] Start revalidation after a member list or routing change (affected drawees only) in src/main/java/com/example/api/ReferenceDataEndpoint.java

**Checkpoint**: rule changes apply on their date with no action.

---

## Group 6: User Story 3 - Prepare paper bundles (P3)

**Goal**: prepared eligible paper items appear in bundles with lists and a clearing log.

**Independent Test**: send files with eligible items for two paper receivers and check contents, order, totals and log.

**Gate**: Phase 2 measurements and the chosen group design, seen by the architect.

### Tests for User Story 3

- [ ] T067 [P] [Ph6] [US3] Write a failing `PaperBundleIntegrationTest`: 650 items give bundles of 300, 300 and 50 in order, an unprepared item is held with the missing step shown, an empty group is discarded, and an item disputed during close is not in the closed list (SC-003, SC-004), in src/test/java/com/example/application/PaperBundleIntegrationTest.java
- [ ] T068 [P] [Ph6] [US3] Write a failing `SortingStreamTest`: encoded, unqualified and remittance streams, an attachment that cannot be removed, and 49,999.99 against 50,000.00 with the bank setting on and off, in src/test/java/com/example/domain/exchange/SortingStreamTest.java

### Implementation for User Story 3

- [ ] T069 [Ph6] [US3] [model: sonnet] [effort: high] Implement sorting streams, required preparation steps (unqualified needs no encoding; a rejected non-amount field only records that a replacement is needed) and the paper lane key, in src/main/java/com/example/domain/exchange/SortingStream.java, src/main/java/com/example/domain/exchange/Preparation.java and src/main/java/com/example/domain/exchange/LaneKey.java
- [ ] T070 [Ph6] [US3] [model: sonnet] [effort: high] Add preparation and placement commands to the item: `assignGroup`, `confirmPlaced`, `releaseGroup`, one group at a time, in src/main/java/com/example/application/ItemEntity.java
- [ ] T071 [P] [Ph6] [US3] [model: sonnet] [effort: high] Implement `ExchangeLaneEntity` with `current` and `rollOver(from)` that advances only when current equals from, with a test, in src/main/java/com/example/application/ExchangeLaneEntity.java and src/test/java/com/example/application/ExchangeLaneEntityTest.java
- [ ] T072 [Ph6] [US3] [model: sonnet] [effort: high] Add `withdraw` (remove when open or closing, flag when closed, ignore when exchanged), amend entry, exchange cycle and close history to the group, in src/main/java/com/example/application/ExchangeGroupEntity.java
- [ ] T073 [Ph6] [US3] [model: sonnet] [effort: high] Implement `PlacementWorkflow` per data-model.md: choose group, assign, add, confirm; release and roll over when the group takes no items; withdraw when confirm is refused, in src/main/java/com/example/application/PlacementWorkflow.java
- [ ] T074 [Ph6] [US3] [model: sonnet] [effort: high] Implement `ItemPlacementConsumer` (starts placement for an eligible, prepared, routed item with no group) in src/main/java/com/example/application/ItemPlacementConsumer.java
- [ ] T075 [P] [Ph6] [US3] [model: sonnet] [effort: high] Implement `ItemWithdrawalConsumer` (withdraws an item whose new decision is not eligible) in src/main/java/com/example/application/ItemWithdrawalConsumer.java
- [ ] T076 [Ph6] [US3] [model: sonnet] [effort: high] Implement `GroupCloseWorkflow`: page entries, recheck each item, withdraw those no longer eligible, then complete close or discard when empty, in src/main/java/com/example/application/GroupCloseWorkflow.java
- [ ] T077 [Ph6] [US3] [model: sonnet] [effort: high] Implement `ExchangeGroupConsumer`: start the close workflow when closing starts and release removed items, in src/main/java/com/example/application/ExchangeGroupConsumer.java
- [ ] T078 [P] [Ph6] [US3] [model: sonnet] [effort: high] Implement `ExchangeGroupsView` (by status; open and created before a time; by receiver and exchange cycle) in src/main/java/com/example/application/ExchangeGroupsView.java
- [ ] T079 [Ph6] [US3] [model: sonnet] [effort: high] Implement `CutOffTimedAction`: close open groups created before the cut-off, one more pass 30 seconds later, then schedule the next; schedule at startup and after a calendar change, in src/main/java/com/example/application/CutOffTimedAction.java and src/main/java/com/example/application/Bootstrap.java
- [ ] T080 [Ph6] [US3] [model: sonnet] [effort: high] Implement `ExchangeGroupEndpoint` reads (`GET /groups`, `GET /groups/{groupId}`, paged items) and `GET /clearing-logs` computed from closed bundles, with total, processing date, delivering clearer and the words `sortingStream`, in src/main/java/com/example/api/ExchangeGroupEndpoint.java
- [ ] T081 [Ph6] [US3] [model: opus] [effort: high] Review races between add, dispute, close and cut-off across src/main/java/com/example/application/PlacementWorkflow.java, src/main/java/com/example/application/GroupCloseWorkflow.java and src/main/java/com/example/application/ExchangeGroupEntity.java, and add a test for each gap found

**Checkpoint**: paper bundles close and list correctly.

---

## Group 7: User Story 4 - Prepare image file groups (P4)

**Goal**: usable image items are grouped by the A10 keys, up to the limit.

**Independent Test**: send files with eligible image items that differ in each key and check the groups.

### Tests for User Story 4

- [ ] T082 [P] [Ph7] [US4] Write a failing `ImageFileGroupIntegrationTest` for User Story 4 scenarios 2 to 4, and scenario 1 with a lowered limit, in src/test/java/com/example/application/ImageFileGroupIntegrationTest.java

### Implementation for User Story 4

- [ ] T083 [P] [Ph7] [US4] [model: sonnet] [effort: medium] Implement the image usability rule (front and back present and usable, black and white at the rule version's DPI range) with a held reason and tests, in src/main/java/com/example/domain/exchange/ImageUsability.java and src/test/java/com/example/domain/exchange/ImageUsabilityTest.java
- [ ] T084 [P] [Ph7] [US4] [model: sonnet] [effort: medium] Add the image lane key (receiver, exchange point or combined point, processing site, currency, direction) in src/main/java/com/example/domain/exchange/LaneKey.java
- [ ] T085 [Ph7] [US4] [model: sonnet] [effort: medium] Place image items into file groups of at most the rule version's limit, reusing placement and close, in src/main/java/com/example/application/PlacementWorkflow.java and src/main/java/com/example/application/ItemPlacementConsumer.java
- [ ] T086 [Ph7] [US4] Run the 90,000-item split once at full size by hand and record the groups formed and close time in specs/001-clearing-exchange-prep/research.md

**Checkpoint**: image groups form and close.

---

## Group 8: User Story 5 - Work decisions and groups on an operations screen (P5)

**Goal**: staff resolve reviews, correct, reopen, close again and mark exchanged, and see files, items and groups on a screen.

**Independent Test**: with prepared synthetic data, find a decision and its reasons, resolve a review item, reopen and close a group again, and mark it exchanged.

**Gate**: before the dispute, preparation and image result routes, security decides who may use them. Before the screen, screen mock M-CLR-1 version 2 (approved 2026-11-28).

### Tests for User Story 5

- [ ] T087 [P] [Ph8] [US5] Write a failing `GroupLifecycleIntegrationTest` for User Story 5 scenarios 3 to 10, in src/test/java/com/example/api/GroupLifecycleIntegrationTest.java
- [ ] T088 [P] [Ph8] [US5] Write a failing `RolePermissionIntegrationTest` that calls every route in contracts/http-api.md with every role and no token, in src/test/java/com/example/api/RolePermissionIntegrationTest.java

### Implementation for User Story 5: actions and permissions

- [ ] T089 [Ph8] [US5] [model: sonnet] [effort: medium] Add `correct`, `raiseFlag`, `confirmFlag`, dispute, preparation and image result commands to the item, each with actor and reason, none setting an outcome, in src/main/java/com/example/application/ItemEntity.java
- [ ] T090 [Ph8] [US5] [model: sonnet] [effort: medium] Apply corrections to grouped items: refuse when the group is closed; amend in place when still eligible in the same lane; otherwise withdraw and place again, in src/main/java/com/example/application/ItemCorrections.java
- [ ] T091 [Ph8] [US5] [model: sonnet] [effort: medium] Add `reopen`, supervisor removal, close again, `markExchanged` with the flagged acknowledgement, and refusal of every change after exchange, in src/main/java/com/example/application/ExchangeGroupEntity.java
- [ ] T092 [Ph8] [US5] [model: sonnet] [effort: medium] Implement `GroupExchangeWorkflow`, which marks each item exchanged page by page, in src/main/java/com/example/application/GroupExchangeWorkflow.java
- [ ] T093 [Ph8] [US5] [model: sonnet] [effort: medium] Start the exchange workflow on `GroupExchanged` in src/main/java/com/example/application/ExchangeGroupConsumer.java
- [ ] T094 [Ph8] [US5] [model: sonnet] [effort: medium] Add flag, correction and flag confirmation routes (operator, supervisor) in src/main/java/com/example/api/ItemEndpoint.java
- [ ] T095 [Ph8] [US5] [model: sonnet] [effort: medium] Add dispute, preparation and image result routes with exactly the roles decided at the Phase 8 gate, and update contracts/http-api.md, in src/main/java/com/example/api/ItemEndpoint.java (needs the gate)
- [ ] T096 [Ph8] [US5] [model: sonnet] [effort: medium] Add reopen, remove, close and exchanged routes with the 409 warning for a flagged group, in src/main/java/com/example/api/ExchangeGroupEndpoint.java
- [ ] T097 [Ph8] [US5] [model: opus] [effort: high] Review every route's roles, actor recording and refusals against FR-036 and FR-037 across src/main/java/com/example/api/

### Implementation for User Story 5: operations screen

- [ ] T098 [P] [Ph9] [US5] [model: sonnet] [effort: medium] Implement `UiEndpoint` serving `static-resources/` under `/ui/**`, in src/main/java/com/example/api/UiEndpoint.java
- [ ] T099 [Ph9] [US5] [model: sonnet] [effort: medium] Build the page shell, tabs and development-only sign-in (unsigned token for a chosen role, labelled as not for real use) from the approved mock discovery/clearing-eligibility/mocks/operations-screen.html, in src/main/resources/static-resources/ui/index.html, app.css and app.js
- [ ] T100 [P] [Ph9] [US5] [model: sonnet] [effort: medium] Build the received files tab: results, cash letters and batches, rejection reasons, items not taken in and attempts, in src/main/resources/static-resources/ui/files.js
- [ ] T101 [P] [Ph9] [US5] [model: sonnet] [effort: medium] Build the items and needs review tabs: outcome, reasons and sections, history, file, cash letter, batch, method, and the resolve actions, in src/main/resources/static-resources/ui/items.js
- [ ] T102 [P] [Ph9] [US5] [model: sonnet] [effort: medium] Build the groups tab: contents, list, totals, clearing log, reopen, remove, close again and mark exchanged with the flagged warning, escaping all data shown, in src/main/resources/static-resources/ui/groups.js
- [ ] T103 [Ph9] [US5] [model: haiku] [effort: low] Run the service with synthetic data and walk through User Story 5 scenarios 1 to 5 and User Story 6 scenario 10 in a browser, saving screenshots and timing how long it takes to find why an item was not eligible (SC-005), in specs/001-clearing-exchange-prep/checklists/screen-walkthrough.md

**Checkpoint**: every user story works through the screen.

---

## Group 9: Polish and cross-cutting checks

- [ ] T104 [P] [Ph9] Check every screen label, list and record says "sorting stream", "settlement stream", "batch" and "bundle" as FR-038 requires, and that no rule text appears (FR-039), across src/main/ and record the result in specs/001-clearing-exchange-prep/checklists/wording.md
- [ ] T105 [P] [Ph9] Run every step of specs/001-clearing-exchange-prep/quickstart.md against a local service and correct the file
- [ ] T106 [P] [Ph9] Write how to run, test and configure the service, with the open decisions and the development-only sign-in warning, in README.md
- [ ] T107 [Ph9] Run `mvn verify` and record the result and the measured figures against the Metrics and Targets table in specs/001-clearing-exchange-prep/plan.md

---

## Dependencies and Execution Order

- Group 1 first, then Group 2.
- Group 3 needs Group 1 and the Phase 1 measurements.
- Group 4 needs Group 3 and the upload proof.
- Groups 5 and 6 need Group 4 and can run at the same time. Group 6 also needs the group proof.
- Group 7 needs Group 6.
- Group 8 needs Group 6. Its action tasks can run beside Group 7. Its screen needs Groups 4 to 7.
- Group 9 is last.
- Tasks that change the same file run in order, even across groups: `ItemEntity`, `ExchangeGroupEntity`, `ItemEndpoint`, `ExchangeGroupEndpoint`, `PlacementWorkflow` and `EligibilityContextLoader`.

### User Story Dependencies

- **US1**: none (decisions need only item data and reference data)
- **US2**: US1, US6 (rechecks items that files brought in)
- **US3**: US1, US6 (bundles hold eligible items taken from files)
- **US4**: US3 (reuses lanes, placement and closing)
- **US5**: US1, US3, US4, US6 (works on decisions, groups and received files)
- **US6**: US1 (each item is checked as it is taken in)

## Parallel Execution Examples

Tasks marked `[P]` touch different files and have no unfinished dependency inside their group.

- **US1**: write the three tests and the synthetic set together; then the item records, rule version and reference records together.
- **US6**: extend the generator and write the validator test together; the added record reader, chunk entity, expiry action and views are separate files.
- **US2**: write the two integration tests together; the rule version endpoint and the recheck timed action are independent.
- **US3**: write the two tests together; the lane entity, withdrawal consumer and groups view are independent.
- **US4**: the usability rule and the image lane key are independent.
- **US5**: the two tests together; the three screen tabs are separate files after the shell exists.

## Implementation Strategy

### MVP first

1. Groups 1 and 2: setup and the two proofs.
2. Group 3: User Story 1. Stop and check the decisions against the synthetic set.
3. Group 4: User Story 6. This is the smallest demonstration a user can try: send a file, see decisions. It waits for the capture system owner's layout and sample file.

### Then add one story at a time

Rule versions (US2), paper bundles (US3), image file groups (US4), then actions and the screen (US5). Run `mvn verify` at each checkpoint.

## Notes

- Commit after each task or small group of tasks.
- Stop and ask when a gate is not met or a measurement fails.
