# Spec Visualize: Cheque Clearing Eligibility and Exchange Preparation (Canada)
<!-- visualize-source: spec.md sha256=fd71c7823b42ef79dd7681507f74c17ba64e97fd03c76de815ccf0887a0cd6c1 -->

**Feature**: Cheque Clearing Eligibility and Exchange Preparation (Canada) | **Spec**: [spec.md](spec.md)

## Color Conventions

| Category | Color | Hex |
|----------|-------|-----|
| Primary / P1 stories, start state | blue | `#2196F3` |
| Secondary / P2 stories, intermediate state | amber | `#FF9800` |
| Tertiary / P3+ stories, success state | green | `#4CAF50` |
| Human actor | green | `#4CAF50` |
| External / out-of-scope system | grey dashed | `#f5f5f5` |
| Terminal / failure state | red | `#F44336` |
| Review / decision point | purple | `#9C27B0` |

## External / Out-of-Scope Systems

External systems have a dashed border, and every connection to them is a dotted arrow.

---

## 1. User Journey Map

```mermaid
flowchart TD
    S6(["P1: Take in an X9 file"])
    S1(["P1: Decide whether an item may be exchanged"])
    S2(["P2: Change the rules on a set date"])
    S3(["P3: Prepare paper bundles"])
    S4(["P4: Prepare image file groups"])
    S5(["P5: Work decisions and groups on an operations screen"])

    S6 -->|"brings in the items"| S1
    S1 -->|"decisions keep a version"| S2
    S1 -->|"eligible paper items"| S3
    S1 -->|"eligible image items"| S4
    S6 -->|"received files to see"| S5
    S1 -->|"decisions and reviews"| S5
    S3 -->|"bundles to manage"| S5
    S4 -->|"file groups to manage"| S5

    style S6 fill:#2196F3,color:#fff
    style S1 fill:#2196F3,color:#fff
    style S2 fill:#FF9800,color:#fff
    style S3 fill:#4CAF50,color:#fff
    style S4 fill:#4CAF50,color:#fff
    style S5 fill:#4CAF50,color:#fff
```

---

## 2. Actor–Goal Overview

```mermaid
flowchart LR
    subgraph actors["Actors"]
        OP(["Operator"])
        SU(["Supervisor"])
        RA(["Rule administrator"])
    end

    subgraph system["Clearing eligibility and exchange preparation"]
        G0["Check and take in each X9 file"]
        G1["Decide whether each item may be exchanged"]
        G2["Load and view rule versions"]
        G3["Prepare paper bundles and image file groups"]
        G4["See received files, decisions, reasons and group contents"]
        G5["Resolve items that need review"]
        G6["Mark a group exchanged"]
        G7["Reopen a group and close it again"]
    end

    subgraph ext["External / Out of Scope"]
        CAP(["Capture system"])
        REF(["Reference data sources"])
        SEND(["Sending system"])
        FILE(["Image file production and sending"])
    end

    OP -->|"views"| G4
    OP -->|"resolves"| G5
    OP -->|"marks"| G6
    SU -->|"views"| G4
    SU -->|"resolves"| G5
    SU -->|"marks"| G6
    SU -->|"reopens"| G7
    RA -->|"manages"| G2

    CAP -.->|"sends X9 files"| G0
    REF -.->|"members, disputes, routing, paper or image"| G1
    SEND -.->|"reports exchanged"| G6
    G3 -.->|"closed file group handed off"| FILE

    style OP fill:#4CAF50,color:#fff
    style SU fill:#4CAF50,color:#fff
    style RA fill:#4CAF50,color:#fff
    style G0 fill:#2196F3,color:#fff
    style G1 fill:#2196F3,color:#fff
    style G2 fill:#FF9800,color:#fff
    style G3 fill:#4CAF50,color:#fff
    style G4 fill:#4CAF50,color:#fff
    style G5 fill:#4CAF50,color:#fff
    style G6 fill:#4CAF50,color:#fff
    style G7 fill:#4CAF50,color:#fff
    style CAP stroke-dasharray:5 5,stroke:#999,fill:#f5f5f5,color:#333
    style REF stroke-dasharray:5 5,stroke:#999,fill:#f5f5f5,color:#333
    style SEND stroke-dasharray:5 5,stroke:#999,fill:#f5f5f5,color:#333
    style FILE stroke-dasharray:5 5,stroke:#999,fill:#f5f5f5,color:#333
```

Who may report disputes, preparation steps and image results after a file arrives is not yet
decided, so no actor is shown doing it.

---

## 3. Entity Relationship Map

```mermaid
flowchart TD
    RF(["Received file"])
    ITEM(["Item"])
    DEC(["Eligibility decision"])
    RULE(["Rule version"])
    GROUP(["Exchange group"])
    LOG(["Clearing log"])
    REF(["Reference data"])

    RF -->|"brings in, by cash letter and batch"| ITEM
    ITEM -->|"has a history of"| DEC
    DEC -->|"made under"| RULE
    REF -->|"informs"| DEC
    GROUP -->|"holds, in order"| ITEM
    REF -->|"separates"| GROUP
    LOG -->|"records the exchange of paper"| GROUP
```

---

## 4. Status Lifecycle

### 4.1 Received file

```mermaid
flowchart TD
    RECV(["Received"]) -->|"malformed, or totals do not match"| REJ(["Rejected, no item taken in"])
    RECV -->|"whole file passes its checks"| ACC["Accepted"]
    RECV -->|"same file already accepted"| REP(["Already received"])
    ACC -->|"every Canadian-dollar item taken in and checked"| DONE(["Items taken in"])

    style RECV fill:#2196F3,color:#fff
    style ACC fill:#FF9800,color:#fff
    style REP fill:#FF9800,color:#fff
    style REJ fill:#F44336,color:#fff
    style DONE fill:#4CAF50,color:#fff
```

### 4.2 Item

```mermaid
flowchart TD
    CAP(["Captured"]) -->|"checked"| ASS["Assessed"]
    ASS -->|"all checks pass"| ELIG["Eligible"]
    ASS -->|"date not reached"| WAIT["Waiting"]
    ASS -->|"flag or missing data"| REV["Needs review"]
    ASS -->|"disqualified"| NOT["Not eligible"]

    WAIT -->|"qualifying date arrives, checked again"| ASS
    REV -->|"data or flag corrected, checked again"| ASS
    REV -->|"flag confirmed"| NOT

    ELIG -->|"placed in a group"| PREP["Prepared"]
    PREP -->|"no longer eligible, removed from open group"| ASS
    PREP -->|"group exchanged"| EXCH(["Exchanged"])

    style CAP fill:#2196F3,color:#fff
    style ASS fill:#FF9800,color:#fff
    style ELIG fill:#FF9800,color:#fff
    style WAIT fill:#FF9800,color:#fff
    style PREP fill:#FF9800,color:#fff
    style REV fill:#9C27B0,color:#fff
    style NOT fill:#F44336,color:#fff
    style EXCH fill:#4CAF50,color:#fff
```

### 4.3 Exchange group

```mermaid
flowchart TD
    OPEN(["Open"]) -->|"full, or cut-off passes"| CLOSED["Closed"]
    CLOSED -->|"supervisor reopens with a reason"| OPEN
    CLOSED -->|"item no longer eligible, group flagged"| CLOSED
    CLOSED -->|"reported exchanged, with a warning if flagged"| EXCH(["Exchanged"])

    style OPEN fill:#2196F3,color:#fff
    style CLOSED fill:#FF9800,color:#fff
    style EXCH fill:#4CAF50,color:#fff
```
