Welcome to the LearningElixir_ChessGame wiki!
```mermaid
sequenceDiagram
    participant P1 as Player 1
    participant S1 as Socket 1
    participant GP as Game Process
    participant PS as PubSub
    participant PR as Presence
    participant S2 as Socket 2
    participant P2 as Player 2

    Note over GP: Game LiveView Process
    Note over PS: Topic: "game:123"
    
    P1->>S1: Join Game
    P2->>S2: Join Game
    
    S1->>PR: Track Player 1
    S2->>PR: Track Player 2
    
    rect rgb(200, 220, 250)
        Note over P1,P2: Game Start
        PR-->>GP: Both players present
        GP->>PS: Broadcast game start
        PS-->>S1: Game started
        PS-->>S2: Game started
    end
    
    rect rgb(220, 250, 220)
        Note over P1,P2: Player 1 Move
        P1->>S1: Move piece
        S1->>GP: handle_event("move")
        GP->>PS: Broadcast new state
        PS-->>S1: Update board
        PS-->>S2: Update board
    end
```


Socket vs Presence 

```mermaid
graph TB
    subgraph "Socket vs Presence Decision Tree"
        Start[State Need] --> Q1{Multiple Users Need It?}
        Q1 -->|No| Socket[Socket State]
        Q1 -->|Yes| Q2{Survives Page Refresh?}
        Q2 -->|No| Socket
        Q2 -->|Yes| Q3{Needs Node Sync?}
        Q3 -->|No| Socket
        Q3 -->|Yes| Presence[Presence State]
    end

    subgraph "Socket Best Cases"
        Socket --> S1[Form Input Values]
        Socket --> S2[Selected Items]
        Socket --> S3[UI Toggle States]
        Socket --> S4[Search Filters]
        Socket --> S5[Pagination State]
    end

    subgraph "Presence Best Cases"
        Presence --> P1[Online Users List]
        Presence --> P2[Game Room Players]
        Presence --> P3[Typing Indicators]
        Presence --> P4[Current User Activity]
        Presence --> P5[Shared Cursors Position]
    end
```

```mermaid
graph TB
    subgraph "Socket Implementation"
        S[Socket Connection] --> WS[WebSocket]
        WS --> EP[Endpoint Configuration]
        EP --> LV[LiveView Process]
        
        LV --> State[Socket State]
        State --> |In Memory|BEAM[BEAM VM Process]
    end

    subgraph "Presence Implementation"
        P[Presence] --> PS[PubSub]
        PS --> |CRDT|Node1[Node 1]
        PS --> |CRDT|Node2[Node 2]
        PS --> |CRDT|Node3[Node 3]
    end
```