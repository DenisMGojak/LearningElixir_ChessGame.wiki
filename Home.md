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