# Plan Visualize: Cheque Clearing Eligibility and Exchange Preparation (Canada)
<!-- visualize-source: plan.md sha256=fab7ac72f2d2d5423e5963c1c5cb34e068f824acac6368c66a9f302574266aa8 spec.md sha256=fd71c7823b42ef79dd7681507f74c17ba64e97fd03c76de815ccf0887a0cd6c1 -->

**Feature**: Cheque Clearing Eligibility and Exchange Preparation (Canada) | **Plan**: [plan.md](plan.md)

## Color Conventions

| Flow Type | Color | Hex |
|-----------|-------|-----|
| Submission: receiving a file | blue | `#2196F3` |
| Processing: intake, placement, closing, rechecks | amber | `#FF9800` |
| Failure: abandoned upload, rejection, item no longer eligible | red | `#F44336` |
| Human action | purple | `#9C27B0` |
| Exchange | green | `#4CAF50` |

Edges in the default colour are reads, views and reference data.

---

## 1. Component Dependencies

Three views of one service, split so each can be read. `ItemEntity` and the reference entities
appear in more than one. Numbers show the order of the main path in each view. An arrow into
the "Reference entities" box means the caller reads all of them.

### 1.1 File intake

```mermaid
flowchart TD
    subgraph ext["External / Out of Scope"]
        CAP(["Capture system"])
    end
    subgraph endpoint["Endpoint"]
        FE["FileEndpoint"]
    end
    subgraph entity["Entity"]
        RF["ReceivedFileEntity"]
        CH["IntakeChunkEntity"]
        ITEM["ItemEntity"]
    end
    subgraph ref["Reference entities"]
        RB["RuleBookEntity"]
        MEM["MemberDirectoryEntity"]
        CAL["BusinessCalendarEntity"]
        ROUTE["ExchangeRoutingEntity"]
    end
    subgraph consumer["Consumer"]
        RFC["ReceivedFileConsumer"]
    end
    subgraph workflow["Workflow"]
        FIW["FileIntakeWorkflow"]
    end
    subgraph timed["Timed Action"]
        EXP["IntakeExpiryTimedAction"]
    end
    subgraph view["View"]
        RFV["ReceivedFilesView"]
        EXV["IntakeExceptionsView"]
    end

    CAP -.->|"① send file"| FE
    FE -->|"② record, accept or reject"| RF
    FE -->|"③ stage item data"| CH
    RF -->|"④ file accepted"| RFC
    RFC -->|"⑤ start"| FIW
    FIW -->|"⑥ read, then delete"| CH
    FIW -->|"⑦ load context"| ref
    FIW -->|"⑧ take in"| ITEM
    FIW -->|"⑨ record progress"| RF

    FE -->|"set"| EXP
    EXP -->|"abandon"| RF
    EXP -->|"delete"| CH
    FE -->|"reads"| RFV
    FE -->|"reads"| EXV
    RF -->|"projects to"| RFV
    RF -->|"projects to"| EXV

    linkStyle 0,1,2 stroke:#2196F3,stroke-width:2px
    linkStyle 3,4,5,6,7,8 stroke:#FF9800,stroke-width:2px
    linkStyle 9,10,11 stroke:#F44336,stroke-width:2px
    style CAP stroke-dasharray:5 5,stroke:#999,fill:#f5f5f5,color:#333
```

### 1.2 Grouping and exchange

```mermaid
flowchart TD
    subgraph ext["External / Out of Scope"]
        SEND(["Sending system"])
        STAFF(["Operations staff"])
    end
    subgraph endpoint["Endpoint"]
        GE["ExchangeGroupEndpoint"]
    end
    subgraph entity["Entity"]
        ITEM["ItemEntity"]
        LANE["ExchangeLaneEntity"]
        GRP["ExchangeGroupEntity"]
    end
    subgraph ref["Reference entities"]
        ROUTE["ExchangeRoutingEntity"]
        CAL["BusinessCalendarEntity"]
        RB["RuleBookEntity"]
        MEM["MemberDirectoryEntity"]
    end
    subgraph consumer["Consumer"]
        IPC["ItemPlacementConsumer"]
        IWC["ItemWithdrawalConsumer"]
        EGC["ExchangeGroupConsumer"]
    end
    subgraph workflow["Workflow"]
        PW["PlacementWorkflow"]
        GCW["GroupCloseWorkflow"]
        GEW["GroupExchangeWorkflow"]
    end
    subgraph timed["Timed Action"]
        COT["CutOffTimedAction"]
    end
    subgraph view["View"]
        GV["ExchangeGroupsView"]
    end

    ITEM -->|"① eligible and prepared"| IPC
    IPC -->|"② start"| PW
    PW -->|"③ lane key"| ROUTE
    PW -->|"④ read, roll over"| LANE
    PW -->|"⑤ assign, confirm, release"| ITEM
    PW -->|"⑥ add, withdraw"| GRP
    COT -->|"⑦ begin close"| GRP
    GRP -->|"⑧ group events"| EGC
    EGC -->|"⑨ start"| GCW
    GCW -->|"⑩ check each again"| ITEM
    GCW -->|"⑪ read, withdraw, complete"| GRP

    SEND -.->|"⑫ report exchanged"| GE
    GE -->|"⑬ exchange, reopen, close"| GRP
    EGC -->|"⑭ start"| GEW
    GEW -->|"⑮ mark exchanged"| ITEM
    GEW -->|"read entries"| GRP

    ITEM -->|"no longer eligible"| IWC
    IWC -->|"withdraw or flag"| GRP
    EGC -->|"release removed items"| ITEM

    STAFF -.->|"reopen, close, mark exchanged"| GE
    COT -->|"query open groups"| GV
    COT -->|"next cut-off"| CAL
    GE -->|"reads"| GV
    GRP -->|"projects to"| GV
    GCW -->|"load context"| ref

    linkStyle 0,1,2,3,4,5,6,7,8,9,10,24 stroke:#FF9800,stroke-width:2px
    linkStyle 11,12,13,14,15 stroke:#4CAF50,stroke-width:2px
    linkStyle 16,17,18 stroke:#F44336,stroke-width:2px
    linkStyle 19 stroke:#9C27B0,stroke-width:2px
    style SEND stroke-dasharray:5 5,stroke:#999,fill:#f5f5f5,color:#333
    style STAFF stroke-dasharray:5 5,stroke:#999,fill:#f5f5f5,color:#333
```

### 1.3 Staff actions, reference data and rechecks

```mermaid
flowchart TD
    subgraph ext["External / Out of Scope"]
        STAFF(["Operations staff"])
    end
    subgraph endpoint["Endpoint"]
        UI["UiEndpoint"]
        IE["ItemEndpoint"]
        RDE["ReferenceDataEndpoint"]
        RVE["RuleVersionEndpoint"]
    end
    subgraph entity["Entity"]
        ITEM["ItemEntity"]
    end
    subgraph ref["Reference entities"]
        MEM["MemberDirectoryEntity"]
        ROUTE["ExchangeRoutingEntity"]
        CAL["BusinessCalendarEntity"]
        RB["RuleBookEntity"]
    end
    subgraph consumer["Consumer"]
        RSC["RecheckScheduleConsumer"]
    end
    subgraph timed["Timed Action"]
        IRT["ItemRecheckTimedAction"]
        RVT["RuleVersionTimedAction"]
    end
    subgraph workflow["Workflow"]
        RVW["RevalidationWorkflow"]
    end
    subgraph view["View"]
        IV["ItemsView"]
    end

    STAFF -.->|"open screen"| UI
    STAFF -.->|"view, correct, confirm"| IE
    STAFF -.->|"load reference data"| RDE
    STAFF -.->|"load versions"| RVE

    IE -->|"commands and reads"| ITEM
    IE -->|"load context"| ref
    IE -->|"reads"| IV
    RDE -->|"members"| MEM
    RDE -->|"routing"| ROUTE
    RDE -->|"calendar"| CAL
    RVE -->|"load"| RB

    ITEM -->|"events"| RSC
    RB -->|"events"| RSC
    RSC -->|"set timer"| IRT
    RSC -->|"set timer"| RVT
    IRT -->|"load context"| ref
    IRT -->|"check again"| ITEM
    RVT -->|"start"| RVW
    RDE -->|"start after a change"| RVW
    RVW -->|"query"| IV
    RVW -->|"load context"| ref
    RVW -->|"check again"| ITEM
    ITEM -->|"projects to"| IV

    linkStyle 1,2,3 stroke:#9C27B0,stroke-width:2px
    linkStyle 11,12,13,14,15,16,17,18,19,20,21 stroke:#FF9800,stroke-width:2px
    style STAFF stroke-dasharray:5 5,stroke:#999,fill:#f5f5f5,color:#333
```

---

## 2. Sequence Diagram

Endpoints that only pass a call through are named in the message.

```mermaid
sequenceDiagram
    participant C as Capture system
    participant FE as FileEndpoint
    participant RF as ReceivedFileEntity
    participant CH as IntakeChunkEntity
    participant FW as FileIntakeWorkflow
    participant I as ItemEntity
    participant K as Consumers
    participant PW as PlacementWorkflow
    participant G as ExchangeGroupEntity
    participant CW as GroupCloseWorkflow
    participant EW as GroupExchangeWorkflow
    participant S as Sending system
    participant O as Operator

    rect rgba(33,150,243,0.15)
        Note over C,CH: Receive the file
        C ->> FE: POST /files as a stream
        FE ->> RF: record attempt
        FE ->> CH: stage item data, images skipped
        FE ->> FE: check structure and totals
    end

    alt file is sound
        FE ->> RF: accept
        FE -->> C: accepted
        rect rgba(255,152,0,0.15)
            Note over RF,I: Take in
            RF -->> K: file accepted
            K ->> FW: start
            loop each chunk
                FW ->> CH: read
                FW ->> I: take in and decide
                FW ->> RF: record progress
                FW ->> CH: delete
            end
        end
    else file is malformed or totals differ
        rect rgba(244,67,54,0.15)
            FE ->> RF: reject
            FE ->> CH: delete chunks
            FE -->> C: rejected with reasons
        end
    end

    rect rgba(255,152,0,0.15)
        Note over I,CW: Placement and close
        I -->> K: eligible and prepared
        K ->> PW: start
        PW ->> G: add item
        G -->> K: group is closing
        K ->> CW: start
        CW ->> I: check each entry again
        CW ->> G: complete close
    end

    rect rgba(76,175,80,0.15)
        Note over G,S: Exchange
        S ->> G: report exchanged, through ExchangeGroupEndpoint
        G -->> K: group exchanged
        K ->> EW: start
        EW ->> I: mark each item exchanged
    end

    rect rgba(156,39,176,0.15)
        Note over O,I: Human review
        O ->> I: correct data or confirm a flag, through ItemEndpoint
        I -->> O: new decision
    end

    rect rgba(244,67,54,0.15)
        Note over I,G: Item no longer eligible
        I -->> K: new decision, not eligible
        K ->> G: withdraw item
        alt group is open
            G ->> G: remove item
        else group is closed
            G ->> G: flag group for staff
        else group is exchanged
            G ->> G: no change
        end
    end
```

---

## 3. Workflow State Machines

`plan.md` lists the calls each workflow makes, not its status names or the exact order. The
boxes are activities, and the order follows the call list.

### 3.1 FileIntakeWorkflow

```mermaid
flowchart TD
    START(["File accepted"]) --> READ["Read next chunk"]
    READ --> TAKE["Load context and take in each item"]
    TAKE --> PROG["Record progress and delete chunk"]
    PROG -->|"more chunks"| READ
    PROG -->|"no more chunks"| DONE(["Intake complete"])

    style START fill:#2196F3,color:#fff
    style READ fill:#FF9800,color:#fff
    style TAKE fill:#FF9800,color:#fff
    style PROG fill:#FF9800,color:#fff
    style DONE fill:#4CAF50,color:#fff
```

### 3.2 PlacementWorkflow

```mermaid
flowchart TD
    START(["Item eligible and prepared"]) --> KEY["Read routing and open group"]
    KEY --> ASSIGN["Assign group on the item"]
    ASSIGN --> ADD["Add item to group"]
    ADD -->|"added"| CONF["Confirm on the item"]
    ADD -->|"cannot add"| REL["Release assignment and roll the lane over"]
    REL --> KEY
    CONF -->|"confirmed"| DONE(["Item in group"])
    CONF -->|"cannot confirm"| WD(["Withdraw from group"])

    style START fill:#2196F3,color:#fff
    style KEY fill:#FF9800,color:#fff
    style ASSIGN fill:#FF9800,color:#fff
    style ADD fill:#FF9800,color:#fff
    style CONF fill:#FF9800,color:#fff
    style REL fill:#F44336,color:#fff
    style WD fill:#F44336,color:#fff
    style DONE fill:#4CAF50,color:#fff
```

### 3.3 GroupCloseWorkflow

```mermaid
flowchart TD
    START(["Group begins closing"]) --> READ["Read a page of entries"]
    READ --> CHECK["Check each item again"]
    CHECK -->|"no longer eligible"| WD["Withdraw item"]
    WD --> NEXT["Next page"]
    CHECK -->|"still eligible"| NEXT
    NEXT -->|"more entries"| READ
    NEXT -->|"all checked, entries remain"| FIX(["Contents fixed"])
    NEXT -->|"no entries remain"| DROP(["Empty group discarded"])

    style START fill:#2196F3,color:#fff
    style READ fill:#FF9800,color:#fff
    style CHECK fill:#FF9800,color:#fff
    style NEXT fill:#FF9800,color:#fff
    style WD fill:#F44336,color:#fff
    style DROP fill:#F44336,color:#fff
    style FIX fill:#4CAF50,color:#fff
```

### 3.4 GroupExchangeWorkflow

```mermaid
flowchart TD
    START(["Group exchanged"]) --> READ["Read a page of entries"]
    READ --> MARK["Mark items exchanged"]
    MARK -->|"more entries"| READ
    MARK -->|"all marked"| DONE(["Done"])

    style START fill:#2196F3,color:#fff
    style READ fill:#FF9800,color:#fff
    style MARK fill:#FF9800,color:#fff
    style DONE fill:#4CAF50,color:#fff
```

### 3.5 RevalidationWorkflow

```mermaid
flowchart TD
    START(["Rule version date, or member or routing change"]) --> QUERY["Query a page of items"]
    QUERY --> RECHECK["Load context and check each again"]
    RECHECK -->|"more items"| QUERY
    RECHECK -->|"all rechecked"| DONE(["Done"])

    style START fill:#2196F3,color:#fff
    style QUERY fill:#FF9800,color:#fff
    style RECHECK fill:#FF9800,color:#fff
    style DONE fill:#4CAF50,color:#fff
```
