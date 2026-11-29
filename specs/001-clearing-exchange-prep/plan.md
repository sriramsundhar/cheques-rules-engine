# Implementation Plan: Cheque Clearing Eligibility and Exchange Preparation

**Branch**: `001-clearing-exchange-prep` | **Date**: 2026-11-28 (revised for X9 intake) | **Spec**: [spec.md](spec.md)
**Input**: Feature specification from `/specs/001-clearing-exchange-prep/spec.md`
**Discovery**: `discovery/clearing-eligibility/understanding.md`, `discovery/clearing-eligibility/mocks/index.md` (there is no `behaviour.md` or `system-map.md`)

**Note**: This file is filled in by the `/akka:plan` command.

## Summary

One Akka service takes in X9 files of cash letters, batches and items. It decides whether each
Canadian-dollar item may be exchanged under Rule A1, records why, and prepares eligible items
as paper bundles or image file groups under Rules A1 and A10. Operations staff work the
results on a screen.

A file is read as a stream. Item data is staged, the whole file is checked, and then a
workflow takes the items in. Images and the file are never stored. The checks are plain Java
with dates and limits held as date-effective rule versions. Each item and each exchange group
is an Event Sourced Entity. See [research.md](research.md).

Two risks are measured first: receiving a large file with images through the service, and one
entity holding the contents of a 40,000-item image group.

## Technical Context

**Language/Version**: Java 21 target (JDK 25 installed)
**Primary Dependencies**: Akka SDK 3.7.3 (`akka-javasdk-parent`). No other runtime dependency; the X9 reader is written here.
**Storage**: Akka entity journals and views. No external database.
**Testing**: JUnit 5, Akka TestKit (`EventSourcedTestKit`, `KeyValueEntityTestKit`, `TestKitSupport`)
**Target Platform**: Akka service, one region
**Project Type**: web service with a small served screen
**Input**: X9 files, assumed ANSI X9.100-187 structure. Neither it nor Payments Canada Standard 015 has been read.
**Performance Goals**: none set by the user. A response time or volume target is needed before sizing.
**Constraints**: entity state under 10 MB; entity requests and replies under 1 MB; images and files never stored; synthetic data only; no rule text reproduced
**Scale/Scope**: assumed for design and tests, not given by the bank: 100,000 items a day, one file up to 20,000 items and 1 GB, image groups up to 40,000, bundles up to 300

## Constitution Check

*GATE: checked before research and again after design, against constitution 1.1.0.*

| Principle | Before research | After design |
|-----------|-----------------|--------------|
| I. Akka SDK first | Pass | Pass. Entities, views, workflows, consumers, timed actions and endpoints only. No added dependency. |
| II. Domain independence | Pass | Pass. Checks, grouping keys and calendar logic are in `domain`. |
| II. API isolation | Pass | Pass. Endpoints own their request and response records. |
| II. Right component | Pass | Pass. See Component Architecture, with rejected alternatives. |
| II. Single responsibility and naming | Pass | Pass. |
| III. Test coverage | Pass | Pass. Each delivery phase has a test that can fail. |
| IV. Simplicity | Pass | Pass, with one watch item below. |

No violation needs justification. Two watch items, neither a constitution violation: the
group entity state can pass the 1 MB cross-region replication limit and the 500 KB
performance target (Phase 2), and a large file upload may exceed server or platform limits
(Phase 1). Both are in the Decisions Log.

## Project Structure

### Documentation (this feature)

```text
specs/001-clearing-exchange-prep/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
├── contracts/
│   ├── http-api.md
│   └── x9-input.md
└── tasks.md             # created by /akka:tasks
```

### Source Code (repository root)

```text
src/
├── main/
│   ├── java/com/example/
│   │   ├── api/             # HTTP endpoints and their records
│   │   ├── application/     # entities, views, workflows, consumers, timed actions, Bootstrap
│   │   └── domain/          # X9 reading, item, eligibility, rule version, reference data, grouping
│   └── resources/
│       ├── application.conf # time zone, baseline rule version, bank settings
│       └── static-resources/  # operations screen
└── test/
    ├── java/com/example/    # unit and integration tests
    └── resources/           # synthetic eligibility set and X9 files
```

**Structure Decision**: One Akka service in the existing project, using the existing
`com.example` packages `api`, `application` and `domain`.

## Component Architecture

| Domain concept / process | Component | Why this component | Rejected alternative and why not (close-call decisions) |
|--------------------------|-----------|--------------------|----------------------------------|
| Reading X9 records, checking structure and totals | plain classes in `domain` | Pure transformation of bytes | A component: no state of its own |
| Receive a file | `FileEndpoint` (HTTP, streamed request) | The caller waits for accept or reject | gRPC client streaming: the sender would have to wrap the file in messages. Revisit if Phase 1 fails |
| Record of each received file | `ReceivedFileEntity` (Event Sourced Entity) | Every upload attempt and result must be explained; makes repeats safe | Key Value Entity: no record of attempts. Workflow state: a rejected file has no process |
| Parsed item data waiting for intake | `IntakeChunkEntity` (Key Value Entity) | Survives restarts, deleted when used, holds no images | Memory only: lost on restart (FR-046). Object storage of the file: breaks FR-047 |
| Take in the items of an accepted file | `FileIntakeWorkflow` | Long, resumable, has a status | Consumer: one handler would run too long. Endpoint request: lost if the caller goes away |
| Start intake | `ReceivedFileConsumer` | Reaction to a recorded acceptance | Direct call from the endpoint: lost if it stops between the two steps |
| Give up on an unfinished upload | `IntakeExpiryTimedAction` | Run once later | Workflow timer: no process exists before acceptance |
| Received files, and items not taken in | `ReceivedFilesView`, `IntakeExceptionsView` | Lists across files, paged | Entity state list: can grow without limit |
| Item and its decision history | `ItemEntity` (Event Sourced Entity) | Every decision and manual action must be explained later | Key Value Entity: it would need a hand-kept history |
| Eligibility checks and exchange method | plain classes in `domain` | Pure calculation | A component: there is no state, schedule or API of its own |
| Gather rule version, members, holidays, routing | plain class `EligibilityContextLoader` | Shared by every caller that checks an item | A component: it keeps nothing |
| Rule versions | `RuleBookEntity` (Event Sourced Entity, one instance) | Who loaded which version matters | Key Value Entity: no record. Entity per version with a View: a decision must not depend on a delayed read |
| Member list | `MemberDirectoryEntity` (Key Value Entity) | Only the current list matters | Event Sourced Entity: nobody consumes changes or needs history |
| Routing, receiver paper or image setting, combination agreements | `ExchangeRoutingEntity` (Key Value Entity) | Current value only | Event Sourced Entity: same reason |
| Holidays and cut-off times | `BusinessCalendarEntity` (Key Value Entity) | Current value only | Configuration file: operations must change it without a deployment |
| Which group is open for a key | `ExchangeLaneEntity` (Key Value Entity) | One writer per key, current value only | View of open groups: delayed, so two groups could be opened |
| Exchange group and its contents | `ExchangeGroupEntity` (Event Sourced Entity) | State machine, audit of reopen and exchange, exact ordered contents | Segment entities: more coordination, kept as the fallback. View: not exact at close |
| Start placing an item | `ItemPlacementConsumer` | Reacts to a recorded fact | Direct call from intake: misses items that become eligible later |
| Withdraw an item that stopped being eligible | `ItemWithdrawalConsumer` | Reaction to a recorded fact | Same consumer as placement: two separate reactions |
| Place an item in a group | `PlacementWorkflow` | Several steps, with an assignment to undo | Consumer calls: no place to undo or see a stuck placement |
| React to group events | `ExchangeGroupConsumer` | Starts close and exchange processes, releases removed items | Calls inside the entity: entities must not call out |
| Close a group | `GroupCloseWorkflow` | Long, paged, must finish | Consumer: no durable progress |
| Mark items exchanged | `GroupExchangeWorkflow` | Up to 40,000 items, paged | Consumer: one handler would run too long |
| Recheck many items after new information | `RevalidationWorkflow` | Long, paged, has a status | Endpoint request: too long |
| Schedule rechecks and rule effective dates | `RecheckScheduleConsumer` | Turns recorded facts into timers | Scheduling in each caller: misses paths |
| Recheck a waiting item; start revalidation on a version date | `ItemRecheckTimedAction`, `RuleVersionTimedAction` | Run once later | Workflow timer: the only content would be waiting. Daily View sweep: depends on a current View |
| Cut-off | `CutOffTimedAction` | Runs on a schedule | Workflow: it is one call per group |
| Items by outcome, drawee and not exchanged | `ItemsView` | Lists across items | Entity reads: only by id |
| Groups by status, age, receiver and cycle | `ExchangeGroupsView` | Lists across groups | Entity reads: only by id |
| Clearing log | computed in the endpoint from `ExchangeGroupsView` and group entities | Derivable | Entity: a copy that must follow every reopen |
| Screen data and manual actions | `ItemEndpoint`, `ExchangeGroupEndpoint`, `RuleVersionEndpoint`, `ReferenceDataEndpoint` (HTTP) | Browser callers | gRPC: not for a browser |
| Operations screen | `UiEndpoint` (HTTP, static files) | Serves the screen | Separate front-end hosting: nothing needs it |

### Calls between the parts

| Caller | Calls |
|--------|-------|
| `FileEndpoint` | `ReceivedFileEntity` (record attempt, accept or reject), `IntakeChunkEntity` (stage), sets `IntakeExpiryTimedAction`, reads `ReceivedFilesView` and `IntakeExceptionsView` |
| `IntakeExpiryTimedAction` | `ReceivedFileEntity` (abandon), `IntakeChunkEntity` (delete) |
| `ReceivedFileConsumer` | starts `FileIntakeWorkflow` when a file is accepted |
| `FileIntakeWorkflow` | reads `IntakeChunkEntity`; reads `RuleBookEntity`, `MemberDirectoryEntity`, `BusinessCalendarEntity`, `ExchangeRoutingEntity`; `ItemEntity` (take in); `ReceivedFileEntity` (progress); deletes the chunk |
| `ItemEndpoint` | `ItemEntity`; the four reference entities for a recheck; reads `ItemsView` |
| `ItemPlacementConsumer` | on `ItemEntity` events, starts `PlacementWorkflow` |
| `ItemWithdrawalConsumer` | on `ItemEntity` events, `ExchangeGroupEntity` (withdraw) |
| `PlacementWorkflow` | `ExchangeRoutingEntity` (lane key); `ExchangeLaneEntity` (read, roll over); `ItemEntity` (assign, confirm, release); `ExchangeGroupEntity` (add, withdraw) |
| `ExchangeGroupConsumer` | starts `GroupCloseWorkflow` and `GroupExchangeWorkflow`; `ItemEntity` (release) |
| `GroupCloseWorkflow` | `ExchangeGroupEntity` (read entries, withdraw, complete close); reference entities; `ItemEntity` (check again) |
| `GroupExchangeWorkflow` | `ExchangeGroupEntity` (read entries); `ItemEntity` (mark exchanged) |
| `CutOffTimedAction` | queries `ExchangeGroupsView`; `ExchangeGroupEntity` (begin close); reads `BusinessCalendarEntity` for the next cut-off |
| `RecheckScheduleConsumer` | on `ItemEntity` and `RuleBookEntity` events, sets the two timed actions |
| `ItemRecheckTimedAction` | reference entities; `ItemEntity` (check again) |
| `RuleVersionTimedAction` | starts `RevalidationWorkflow` |
| `ReferenceDataEndpoint` | the three reference Key Value Entities; starts `RevalidationWorkflow` after a member or routing change |
| `RevalidationWorkflow` | queries `ItemsView`; reference entities; `ItemEntity` (check again) |
| `ExchangeGroupEndpoint` | `ExchangeGroupEntity`; reads `ExchangeGroupsView` |
| `RuleVersionEndpoint` | `RuleBookEntity` |

### How the parts work together

1. The capture system posts a file. `FileEndpoint` reads it as a stream, skips image data,
   and stages item data in chunks.
2. The whole file is checked. A bad file is rejected and its chunks deleted. A good file is
   accepted and `FileIntakeWorkflow` takes in and checks each item.
3. A waiting decision sets a timer. An eligible and prepared item starts a
   `PlacementWorkflow`.
4. The group closes when full, at a cut-off, or when a supervisor closes it again. Each entry
   is checked again before the contents are fixed.
5. A later dispute or correction records a new decision. The item is withdrawn from an open
   group, or its closed group is flagged.
6. Exchange is recorded on the group, then on each item.

## Complexity Tracking

No constitution violation to justify.

## Delivery Phases

Critical path: Phase 1, Phase 3, Phase 4, Phase 6, Phase 8, Phase 9. Phase 2 must finish
before Phase 6. Phases 1 and 2 can run together, as can 5 with 6, and 7 with 8.

### Phase 1: Large file upload proof

- **Goal**: Show that the service can receive a large file with images as a stream, or choose another way to send files.
- **Steps**: streamed upload route that reads and discards bytes; X9 record framing that skips image data; synthetic files of 100 MB and 1 GB; find the server size and time limits; measure memory and time locally, and on a deployed service if the user approves a deployment.
- **Parallel with**: Phase 2
- **Acceptance test**: `LargeFileUploadIntegrationTest` sends a 1 GB synthetic stream and gets the right record count with heap capped at 512 MB. Times and limits are recorded in research.md.
- **Gate**: file transfer review (see Review Gates)
- **Risk**: server or platform limits stop large files.
- **Rollback**: delete the proof route; nothing else depends on it yet.
- **Size**: S

### Phase 2: Group capacity proof

- **Goal**: Show that one group entity can hold, close and page 40,000 items, or switch to segments.
- **Steps**: group domain type and `ExchangeGroupEntity` with add, close and paged read; 40,000 adds; measure snapshot size, add latency, reload time and a 40,000-item verification pass; choose `snapshot-every`.
- **Parallel with**: Phase 1
- **Acceptance test**: `ExchangeGroupCapacityIntegrationTest` adds 40,000 items, the 40,001st is refused, paged reads return all in order, and serialized state is under 5 MB.
- **Gate**: group size review
- **Risk**: state or latency is too high, which changes the group design.
- **Rollback**: delete the group entity; nothing else depends on it yet.
- **Size**: S

### Phase 3: Eligibility decision (User Story 1)

- **Goal**: Given item data, record an outcome, reasons, sections, method and rule version.
- **Steps**: domain checks and reason texts; method rule; `ItemEntity`; reference data entities and endpoint; item read routes with role checks; `ItemsView`; synthetic test set.
- **Parallel with**: none
- **Acceptance test**: `EligibilityRulesTest` and the synthetic set give the expected outcome and method for every item (SC-002); `ItemEntityTest` covers User Story 1 scenarios.
- **Gate**: data model review before the first entity events are written
- **Risk**: a rule is read wrongly. Compliance has not reviewed the readings.
- **Rollback**: revert the phase commits; the proofs stay.
- **Size**: L

### Phase 4: X9 file intake (User Story 6)

- **Goal**: A file sent by the capture system becomes checked items, or is rejected whole.
- **Steps**: record parser and added-record reader; structure and total checks; `ReceivedFileEntity`, chunks, `FileIntakeWorkflow`; repeats; received file views and routes; synthetic file generator.
- **Parallel with**: none
- **Acceptance test**: `FileIntakeIntegrationTest` covers User Story 6 scenarios 1 to 9; every rejection reason leaves no item (SC-007); every item names its file, cash letter and batch (SC-008); a restart during intake takes in every item once; no stored state holds image bytes (FR-047).
- **Gate**: added record layout and a synthetic sample file from the capture system owner
- **Risk**: the real files differ from the assumed structure.
- **Rollback**: remove the file routes and intake components; decisions keep working in tests.
- **Size**: L

### Phase 5: Rule versions and waiting items (User Story 2)

- **Goal**: Load a future version; waiting items are checked again on their day.
- **Steps**: `RuleBookEntity` and endpoint; injected clock; recheck timers; `RevalidationWorkflow`.
- **Parallel with**: Phase 6
- **Acceptance test**: `RuleVersionIntegrationTest` shows the limit changing on the date and the old decision unchanged (SC-006); `WaitingItemRecheckIntegrationTest` moves the clock and sees a new decision; the pre-authorized debit passes on 2028-11-30 and fails on 2028-12-01.
- **Gate**: none
- **Risk**: day boundaries and time zone errors.
- **Rollback**: the baseline version stays in force; remove the version routes and timers.
- **Size**: M

### Phase 6: Paper bundles (User Story 3)

- **Goal**: Prepared eligible paper items appear in bundles with lists and a clearing log.
- **Steps**: preparation steps and sorting streams; lanes; `PlacementWorkflow`; withdrawal; `GroupCloseWorkflow`; cut-off timer; `ExchangeGroupsView`; clearing log.
- **Parallel with**: Phase 5
- **Acceptance test**: `PaperBundleIntegrationTest` gets bundles of 300, 300 and 50 in order, holds out an unprepared item, and discards an empty group; a test that disputes an item during close shows it is not in the closed list (SC-003).
- **Gate**: none
- **Risk**: races between adding, disputing and closing.
- **Rollback**: stop the consumers and timers; intake and decisions keep working.
- **Size**: L

### Phase 7: Image file groups (User Story 4)

- **Goal**: Usable image items are grouped by the A10 keys, up to 40,000.
- **Steps**: image presence and quality; image lane keys and combination agreements; reuse placement and close.
- **Parallel with**: Phase 8
- **Acceptance test**: `ImageFileGroupIntegrationTest` covers User Story 4 scenarios 2 to 4; the 90,000-item split of scenario 1 is checked with a lowered limit in tests and once at full size by hand.
- **Gate**: none
- **Risk**: close time for a full group is long.
- **Rollback**: refuse image placement; paper is unaffected.
- **Size**: M

### Phase 8: Group lifecycle, reviews and roles (User Story 5, without the screen)

- **Goal**: Resolve reviews, report disputes and later results, reopen, close again and mark exchanged, with every permission enforced.
- **Steps**: corrections and flag confirmations; disputes, preparation and image results after intake; reopen and removal; `GroupExchangeWorkflow`; flagged exchange warning; role tests.
- **Parallel with**: Phase 7
- **Acceptance test**: `GroupLifecycleIntegrationTest` covers User Story 5 scenarios 3 to 10; `RolePermissionIntegrationTest` tries every route with every role and gets the result in the contract.
- **Gate**: permissions decision for reports after intake and for reference data
- **Risk**: a permission is too wide.
- **Rollback**: remove the manual action routes; grouping keeps working.
- **Size**: M

### Phase 9: Operations screen (User Story 5)

- **Goal**: Staff do the work of User Story 5, and see received files, in a browser.
- **Steps**: build from the approved mock; add the received files screen from its updated mock; connect to the API; development sign-in only.
- **Parallel with**: none
- **Acceptance test**: a browser walkthrough of User Story 5 scenarios 1 to 5 and User Story 6 scenario 10 against a local service, with screenshots; finding why an item was not eligible takes under 1 minute (SC-005).
- **Gate**: updated mock with received files, approved
- **Risk**: sign-in for real users depends on an unknown identity provider.
- **Rollback**: remove the static files and `UiEndpoint`; the API stays.
- **Size**: M

## Review Gates

| Before | Artifact to see | Reviewer | State |
|--------|-----------------|----------|-------|
| Phase 3 | Phase 1 measurements and the way files are sent | architect | open |
| Phase 3 | [data-model.md](data-model.md), with the check table | product owner and compliance | open |
| Phase 4 | layout of the bank's added records, and a synthetic sample file; [contracts/x9-input.md](contracts/x9-input.md) | item capture system owner | open |
| Phase 6 | Phase 2 measurements and the choice of group design | architect | open |
| Phase 8 | role table in [contracts/http-api.md](contracts/http-api.md) | security and clearing operations | open |
| Phase 9 | mock M-CLR-1 version 1, `discovery/clearing-eligibility/mocks/operations-screen.html` | product owner | approved 2026-11-25 |
| Phase 9 | mock showing received files and an item's file, cash letter and batch | product owner | not made yet |

## Baseline

none: the spec is not a modernization, `discovery/clearing-eligibility/` has no `system-map.md` or `behaviour.md`, no finding measures today's process, and there is no `.akka/discovery/timing.json`.

## Metrics and Targets

| Target | Serves | How and when measured |
|--------|--------|-----------------------|
| 100% of decisions show outcome, sections, time and version | SC-001 | assertion over the synthetic set, Phase 3 |
| 100% expected outcomes on the synthetic set | SC-002 | `SyntheticEligibilityTest`, Phase 3 and every later phase |
| No ineligible item in a closed group | SC-003 | contents checked against decisions, Phases 6 and 7 |
| Limits and keys never broken | SC-004 | group tests, Phases 6 and 7 |
| Find why an item was not eligible in under 1 minute | SC-005 | timed walkthrough, Phase 9 |
| A loaded version applies on its date with no action | SC-006 | `RuleVersionIntegrationTest`, Phase 5 |
| No item from a rejected file; every rejection reason covered | SC-007 | `FileIntakeIntegrationTest`, Phase 4 |
| Every item traces to file, cash letter and batch | SC-008 | `FileIntakeIntegrationTest`, Phase 4 |
| No target yet: largest file, upload time, intake rate, full group close time | no requirement | measured in Phases 1, 2 and 4, reported to clearing operations |

## Model Plan

| Phase | Purpose | Model | Effort | Cost | Speed | Accuracy | Why |
|-------|---------|-------|--------|------|-------|----------|-----|
| Phase 1 | design | Opus 5.5 | high | highest | lowest | highest | The way files arrive shapes intake |
| Phase 1 | implementation | Sonnet 5.5 | medium | medium | medium | medium | A narrow proof |
| Phase 2 | design | Opus 5.5 | high | highest | lowest | highest | A wrong group design spreads to later phases |
| Phase 2 | implementation | Sonnet 5.5 | medium | medium | medium | medium | A narrow proof |
| Phase 3 | design | Opus 5.5 | high | highest | lowest | highest | Rule readings and event shapes are hard to change |
| Phase 3 | implementation | Sonnet 5.5 | medium | medium | medium | medium | Fixed check table |
| Phase 3 | review | Opus 5.5 | high | highest | lowest | highest | A missed rule sends a barred item |
| Phase 4 | design | Opus 5.5 | high | highest | lowest | highest | A parsing error corrupts every item |
| Phase 4 | implementation | Sonnet 5.5 | high | medium | medium | medium | Byte-level parsing needs care |
| Phase 4 | review | Opus 5.5 | high | highest | lowest | highest | Totals, repeats and restarts are easy to get wrong |
| Phase 5 | implementation | Sonnet 5.5 | medium | medium | medium | medium | Known timer and entity patterns |
| Phase 6 | implementation | Sonnet 5.5 | high | medium | medium | medium | Concurrency needs care |
| Phase 6 | review | Opus 5.5 | high | highest | lowest | highest | Races are easy to miss |
| Phase 7 | implementation | Sonnet 5.5 | medium | medium | medium | medium | Reuses Phase 6 |
| Phase 8 | implementation | Sonnet 5.5 | medium | medium | medium | medium | Follows the contract |
| Phase 8 | review | Opus 5.5 | high | highest | lowest | highest | Permission errors matter |
| Phase 9 | implementation | Sonnet 5.5 | medium | medium | medium | medium | Follows the approved mocks |
| Phase 9 | visual checks | Haiku 5.5 | low | lowest | highest | lowest | Many small checkable screenshots |

Downgrade rule: at 85% of the plan allowance every sub-agent moves one tier down. The AI does
not change the main session. Exceptions: the Phase 3, 4 and 6 reviews stay on the highest
tier.

Rough relative estimate: Phases 3, 4 and 6 are the largest, Phases 1 and 2 the smallest, the
others in between. No prices were given.

## Decisions Log

No `understanding.md` Decisions Raised item is open (the section says none), and there is no
`behaviour.md`.

| Decision | Recommendation and reason | Owner | Status |
|----------|---------------------------|-------|--------|
| Input of new items | X9 files only, with cash letters, batches and items | product owner | decided 2026-11-28 |
| Data the standard records lack | Carried inside the file in records the bank defines | product owner | decided 2026-11-28 |
| Paper or image | Set per receiving institution; kinds barred from images go on paper | product owner | decided 2026-11-28 |
| Bad file | Reject the whole file | product owner | decided 2026-11-28 |
| Who sends files | A capture system identity with no staff permissions | product owner | decided 2026-11-28 |
| Images and files | Not kept | product owner | decided 2026-11-28 |
| If large files cannot be received | The sender splits files by cash letter. It keeps FR-047, which temporary file storage would not | architect | open |
| HTTP or gRPC to receive files | HTTP, because X9 is handled as a file. Revisit after Phase 1 | architect | open |
| X9 reader written here or a library | Written here: only the records needed, no new dependency | architect | open |
| Same file header identity with different content | Reject it as a reused identity, so nothing is silently ignored | item capture system owner | open |
| Group contents in one entity or in segments | One entity, because add and close are then atomic. Confirm with Phase 2 | architect | open |
| Must the service run in more than one region | Decide before Phase 2 ends. One region as planned; more than one means segments | architect | open |
| Who reports disputes, preparation steps and image results after intake | Disputes and preparation by operators and supervisors; image results by the capture system. No role is allowed until decided | security | open |
| Who loads members, routing, receiver settings and calendar | Rule administrators, who already control what decides outcomes | clearing operations | open |
| Identity provider and how staff sign in | Use the bank's token issuer; the development sign-in is not for real users | security | open |
| Outcome when several reasons apply | Not eligible, then needs review, then waiting. The strictest result wins | compliance | open |
| Check every item again at close | Yes, because it is the only way to hold SC-003 against races | architect | open |
| An eligible item a supervisor removes from a reopened group | It joins the next group, so it is not stranded | clearing operations | open |
| Route per drawee institution | One route per institution until real routing data is known | clearing operations | open |
| Business time zone | `America/Toronto`, configurable | clearing operations | open |
| Volume, file sizes, files a day and response targets | Give them before Phase 1 ends | clearing operations | open |
| Retention of items, decisions and file records | Keep everything until decided | compliance | open |
| Amount limit on images and the pre-authorized debit end date | Keep the spec's working positions and confirm | compliance | open |
| Item, file and rule history: event sourced | Yes, for audit | architect | open |
