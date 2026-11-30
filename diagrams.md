```mermaid
flowchart TB
    subgraph OFF["(a) Traditional Off-Chain Survey"]
        direction LR
        U1[User / Browser] --> FE1[Frontend UI]
        FE1 -->|HTTP / REST API| BE1[Centralized Backend Server]
        BE1 -->|SQL / NoSQL| DB1[(Centralized DBMS)]
    end

    subgraph ON["(b) Fully On-Chain Survey DApp"]
        direction LR
        U2[User + Wallet] --> FE2[Frontend UI]
        FE2 -->|Signed TX / Write| BC[Blockchain Network]
        FE2 -.->|RPC Get-Method / Read| BC
        subgraph SC["Smart Contract"]
            direction TB
            LOG[Contract Logic / Validation]
            ST[(Dedicated On-Chain Storage)]
            LOG <--> ST
        end
        BC --> SC
    end
```
Architectural comparison between (a) a traditional off-chain online survey system and (b) a fully on-chain survey decentralized application.

```mermaid
flowchart LR
    C[Creator EOA] -->|Synchronous TX:<br/>createSurvey| FN
    R[Respondent EOA] -->|Synchronous TX:<br/>submitAnswer| FN

    subgraph EVM["Monolithic Survey Smart Contract (EVM)"]
        direction TB
        FN["Contract Functions<br/>(Sequential Execution)"]
        subgraph ST["Shared Persistent Storage (256-bit Slots)"]
            M1[("mapping: surveyId → Survey")]
            M2[("mapping: surveyId → addr → Answer")]
        end
        LOG["Event Logs (Frontend Indexing)"]
        FN <--> ST
        FN --> LOG
    end
```
Typical monolithic smart contract execution and shared mapping storage model for an on-chain survey on Ethereum (EVM).

```mermaid
flowchart LR
    C[Creator] -->|External Msg| WC["Creator Wallet<br/>(Smart Contract)"]
    R[Respondent] -->|External Msg| WR["Respondent Wallet<br/>(Smart Contract)"]

    WC -->|Async Internal Msg:<br/>create_survey| M

    subgraph TON["Sharded Actor Architecture (TON / TVM)"]
        direction TB
        M["Master Factory Contract<br/>(Survey Registry)"]
        S0["Child Contract: Survey #0<br/>(Isolated Cell DAG State)"]
        S1["Child Contract: Survey #1<br/>(Isolated Cell DAG State)"]
        M -.->|Async Deploy via<br/>Deterministic StateInit| S0
        M -.->|Async Deploy via<br/>Deterministic StateInit| S1
    end

    WR -->|Direct Async Internal Msg:<br/>submit| S0
```
Asynchronous actor and master–child contract sharding architecture for an on-chain survey on TON (TVM).

```mermaid
flowchart LR
    OWN([Contract Owner])
    CRE([Survey Creator])
    RES([Respondent])
    OBS([Public Observer])

    subgraph SYS["TON On-Chain Survey DApp"]
        direction TB
        subgraph MASTER["SurveyDApp (Master Factory)"]
            UC1(("Transfer Ownership<br/>(op 0x13)"))
            UC2(("Create Survey &<br/>Deploy Child (op 0x11)"))
            UC3(("Query Survey Count &<br/>Deterministic Address"))
        end

        subgraph CHILD["Survey (Child Contract per Survey)"]
            UC4(("Close Survey<br/>(op 0x14)"))
            UC5(("Submit Validated<br/>Answers (op 0x12)"))
            UC6(("Read Info, Questions,<br/>Tallies & Responses"))
        end
    end

    OWN --> UC1
    CRE --> UC2
    CRE --> UC4
    RES --> UC5
    OBS --> UC3
    OBS --> UC6
    CRE -.-> UC3
    RES -.-> UC6
```
Use case diagram showing system actors and operations across the SurveyDApp master factory and per-survey Survey child contracts.

```mermaid
sequenceDiagram
    autonumber
    actor Creator
    participant FE as Web Frontend / Wallet
    participant Master as SurveyDApp (Master)
    participant Child as Survey #id (Child)
    actor Respondent

    Note over Creator,Child: Phase 1: Survey Creation & Deployment
    Creator->>FE: Define questions (1..10)
    FE->>Master: op::create_survey (0x11) + drafts + >= 0.05 TON
    Master->>Master: Validate questions & compute StateInit(id)
    Master->>Child: Deploy StateInit + op::init_survey (0x15) + validated questions
    Master->>Master: next_survey_id += 1
    Child->>Child: Verify sender == master & uninitialized; set is_open = 1

    Note over Child,Respondent: Phase 2: Discovery & Response Submission
    Respondent->>FE: Open survey link / ID
    FE-->>Master: get_survey_address(id) [read-only]
    FE-->>Child: get_survey_info(), get_question(i) [read-only]
    Respondent->>FE: Fill choice/text answers
    FE->>Child: op::submit (0x12) + answers dict + >= 0.05 TON
    Child->>Child: Check open, not duplicate, validate answers & update tallies
    Child->>Child: Reserve storage_deposit (0.01 TON)
    Child-->>Respondent: Refund unused msg_value (mode 128)

    Note over Creator,Child: Phase 3: Reading Results & Closing
    FE-->>Child: get_question(i) [tallies], get_response(r) [read-only]
    Creator->>Child: op::close_survey (0x14)
    Child->>Child: Verify sender == creator; set is_open = 0
```
Sequence diagram of the asynchronous survey creation, response submission, read-only inspection, and closing lifecycle.

```mermaid
classDiagram
    class SurveyDApp {
        -MsgAddress owner_address
        -uint32 next_survey_id
        -Cell survey_code
        +op_create_survey(0x11)
        +op_change_owner(0x13)
        +get_survey_count() int
        +get_survey_address(int survey_id) slice
        +get_owner() slice
    }

    class Survey {
        -MsgAddress master
        -uint32 survey_id
        -MsgAddress creator
        -uint1 is_open
        -uint8 question_count
        -uint32 response_count
        -HashmapE~8,Question~ questions
        -HashmapE~256,uint32~ answered
        -HashmapE~32,Response~ responses
        +op_init_survey(0x15)
        +op_submit(0x12)
        +op_close_survey(0x14)
        +get_survey_info() tuple
        +get_question(int index) tuple
        +get_response(int index) tuple
        +get_response_index(slice respondent) int
        +has_answered(slice respondent) int
    }

    SurveyDApp "1" --> "0..*" Survey : deploys via deterministic StateInit
```
Contract class diagram detailing persistent storage fields, message opcodes, and read-only getters of SurveyDApp and Survey.

```mermaid
erDiagram
    SURVEY_DAPP ||--o{ SURVEY : "deploys (next_survey_id)"
    SURVEY ||--|{ QUESTION : "questions [HashmapE 8]"
    SURVEY ||--o{ ANSWERED_INDEX : "answered [HashmapE 256]"
    SURVEY ||--o{ RESPONSE : "responses [HashmapE 32]"
    QUESTION ||--o| OPTIONS_CELL : "choice ref ^options"
    QUESTION ||--o| VOTES_CELL : "choice ref ^votes"
    RESPONSE ||--|{ ANSWER_CELL : "answers [HashmapE 8]"
    ANSWERED_INDEX }o--|| RESPONSE : "points to response_index"

    SURVEY_DAPP {
        MsgAddress owner_address
        uint32 next_survey_id
        Cell survey_code
    }

    SURVEY {
        uint32 survey_id PK
        MsgAddress master
        MsgAddress creator
        uint1 is_open
        uint8 question_count
        uint32 response_count
    }

    QUESTION {
        uint8 question_index PK
        uint8 qtype
        uint16 min_count
        uint16 max_count
        uint1 ascii_only
        Cell text_ref
    }

    OPTIONS_CELL {
        uint8 option_count
        bytes len_prefixed_labels
    }

    VOTES_CELL {
        uint32 opt0_votes
        uint32 opt1_votes
        uint32 opt2_votes
        uint32 opt3_votes
        uint32 opt4_votes
    }

    ANSWERED_INDEX {
        uint256 respondent_addr_hash PK
        uint32 response_index FK
    }

    RESPONSE {
        uint32 response_index PK
        MsgAddress respondent
    }

    ANSWER_CELL {
        uint8 question_index PK
        uint8 choice_bitmask
        snake_utf8 text_payload
    }
```
Entity-relationship model of the Cell and dictionary (HashmapE) on-chain storage schema across SurveyDApp and Survey.

```mermaid
flowchart TD
    START([Receive op::submit 0x12]) --> C1{"msg_value >= 0.05 TON<br/>AND is_open == 1?"}
    C1 -- No --> ERR1["Revert (408 / 403)"]
    C1 -- Yes --> C2{"hash(sender) in<br/>answered dict?"}
    C2 -- Yes --> ERR2["Revert: already_answered (404)"]
    C2 -- No --> LOOP["Initialize i = 0, stored = empty dict"]

    LOOP --> HAS{"Answer exists for<br/>question i?"}
    HAS -- No --> ERR3["Revert: missing_answer (411)"]
    HAS -- Yes --> QTYPE{"Question type?"}

    QTYPE -- "Choice (0)" --> CH1["Check 8-bit bitmask, 0 refs,<br/>mask < (1 << option_count)"]
    CH1 --> CH2["Increment selected option counters<br/>in 5 x uint32 votes cell"]
    CH2 --> CH3{"min_count <= selected<br/><= max_count?"}
    CH3 -- No --> ERR4["Revert: bad_choice (405)"]
    CH3 -- Yes --> SAVEA["Store validated answer in stored[i]"]

    QTYPE -- "Text (1)" --> TX1["Traverse snake cells:<br/>check byte alignment, refs <= 1,<br/>bytes & cell depth bounds"]
    TX1 --> TX2["Process 31-byte SWAR chunks:<br/>count UTF-8 char starts;<br/>if ascii_only, check 0x20..0x7E"]
    TX2 --> TX3{"min_count <= chars<br/><= max_count?"}
    TX3 -- No --> ERR5["Revert: bad_text (410) /<br/>char_not_allowed (412)"]
    TX3 -- Yes --> SAVEA

    SAVEA --> NEXT{"i + 1 < question_count?"}
    NEXT -- Yes --> LOOP
    NEXT -- No --> COMMIT["Persist updated questions, answered,<br/>responses & response_count++"]
    COMMIT --> RESERVE["raw_reserve (+0.01 TON storage_deposit)<br/>& refund excess TON (mode 128)"]
    RESERVE --> DONE([Transaction Complete])
```
Flowchart of the on-chain validation, tallying, and storage commit pipeline inside Survey::op::submit.
