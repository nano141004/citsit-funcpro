# Functional Programming Concepts in Cabo Card Game

This document provides a thorough analysis of the functional programming concepts implemented in the `cabo-card-functional-main` project. This project implements the card game "Cabo" using Haskell.

---

## 1. Algebraic Data Types (ADTs)

### Concept Definition
ADTs allow us to model data by combining other types (Product Types) or choosing between types (Sum Types). They are fundamental for representing the state and domain logic of the game.

### Code Evidence (`src/Card.hs` & `src/GameStates.hs`)
```haskell
-- Sum Type: Represents the card suits
data Suit = Hearts | Diamonds | Clubs | Spades | Red | Black
  deriving (Show, Eq, Generic, ToJSON, FromJSON)

-- Product Type: A Card consists of a Rank, Suit, and Powerup
data Card = Card {rank :: Rank, suit:: Suit, powerup :: Powerup} 
  deriving (Eq, Generic, ToJSON, FromJSON)

-- Sum Type with Fields: Represents the different phases of the game
data GamePhase
    = InitialPeekPhase [Int]    
    | InitPeekFeedback Int [Int] 
    | DrawPhase
    | DiscardPhase
    | TimpaRound 
        { targetRank :: Rank
        , originIdx :: Int
        , askingIdx :: Int
        , savedPowerup :: Powerup
        }
    | ResolvePowerup Powerup
    | PostRoundDecision       
    | GameOver
    deriving (Show, Eq, Generic, ToJSON, FromJSON)
```

### Detailed Analysis
-   **`Suit`, `Rank`, `Powerup` (Sum Types)**: These types enumerate all possible values for card properties, ensuring type safety.
-   **`Card` (Product Type)**: Combines `Rank`, `Suit`, and `Powerup` into a single entity.
-   **`GamePhase` (Sum Type)**: This is a powerful use of ADTs. It models the state machine of the game.
    -   Simple states like `DrawPhase` have no extra data.
    -   Complex states like `TimpaRound` (Stacking) carry all the context needed for that specific phase (target rank, who started it, who is being asked). This makes "invalid states" unrepresentable; you can't have a `targetRank` when you are in `DrawPhase`.

---

## 2. Pattern Matching

### Concept Definition
Checking values against patterns to choose code paths and deconstruct data.

### Code Evidence (`src/GameRules.hs` & `src/Card.hs`)
```haskell
-- Deconstructing GameAction to get the actor ID
getActor :: GameAction -> Int
getActor (DrawAction playerId)         = playerId
getActor (DiscardAction playerId _)    = playerId
getActor (TimpaAction playerId _)      = playerId
-- ...

-- Defining rules based on Rank and Suit
powerRules :: Rank -> Suit -> Powerup
powerRules Joker Black      = PeekDouble
powerRules Joker Red        = Normal
powerRules King Clubs       = PeekSwitch
-- ...
```

### Detailed Analysis
-   **`getActor`**: Instead of writing a long `if-else` chain or checking types, pattern matching extracts the `playerId` from every variant of `GameAction`.
-   **`powerRules`**: This function defines the game logic for card powers. It matches specific combinations (like `King` of `Clubs`) to assign specific `Powerup`s. This is much more readable and less error-prone than nested conditional logic.

---

## 3. Higher-Order Functions (HOF)

### Concept Definition
Functions that take other functions as arguments or return them as results.

### Code Evidence (`src/GameRules.hs` & `src/Player.hs`)
```haskell
-- Custom Operator for combining rules
infixl 0 .&&.
(.&&.) :: Rule -> Rule -> Rule
(r1 .&&. r2) ofGameState action = r1 ofGameState action >> r2 ofGameState action

-- Using map and sum
handScore :: Hand -> Int
handScore (Hand hands) = sum (map cardValue hands)
```

### Detailed Analysis
-   **`.&&.` Operator**: This is a custom HOF that takes two `Rule` functions and returns a new `Rule` function. It combines them using the monadic `>>` operator. This allows composing complex rules from simple ones: `gameRules = isPlayerTurn .&&. isPhaseCorrect .&&. isValidIndex`.
-   **`handScore`**: Uses `map` to transform a list of `Card`s into a list of `Int`s (values), and then `sum` to calculate the total. This is the standard functional way to process lists.

---

## 4. Monads

### Concept Definition
A structure for sequencing computations with context.

### Code Evidence 1: `Either` Monad (`src/GameEngine.hs`)
```haskell
updateGame :: GameState -> GameAction -> Either String GameState
updateGame ofGameState action = do
    gameRules ofGameState action      -- Rule Check
    applyAction ofGameState action    -- Apply Action
```

### Detailed Analysis
-   **Context**: Success (`Right`) or Failure with an error message (`Left`).
-   **Sequencing**: The `do` notation sequences the rule check and the action application.
    -   If `gameRules` returns `Left "Error"`, the computation stops, and `updateGame` returns that error.
    -   If it returns `Right ()`, execution proceeds to `applyAction`.
-   **Why it's used**: It separates error handling from the "happy path" logic.

### Code Evidence 2: `IO` Monad (`app/Main.hs`)
```haskell
gameLoop :: GameState -> IO ()
gameLoop state = do
    printState state
    -- ...
    input <- getLine
    -- ...
    gameLoop newState
```

### Detailed Analysis
-   **Context**: Interaction with the outside world (Console I/O).
-   **Sequencing**: It sequences printing the state, reading user input, and recursively calling the loop with the new state.

---

## 5. Immutability & State Management

### Concept Definition
Data structures are never modified in place. "Updating" means creating a new copy with specific fields changed.

### Code Evidence (`src/GameEngine.hs`)
```haskell
logicDraw :: GameState -> Either String GameState
logicDraw ofGameState =
    -- ...
            in Right $ ofGameState 
                { drawDeck      = rest
                , players       = newPs
                , phase         = DiscardPhase
                , logs          = logs ofGameState ++ ["Draw new card."] 
                }
```

### Detailed Analysis
-   **Record Update Syntax**: `ofGameState { phase = DiscardPhase }` creates a *new* `GameState` record that is identical to `ofGameState` except for the `phase` field.
-   **Pure Functions**: `logicDraw` takes a state and returns a new state. It does not mutate any global variable. This makes the game logic deterministic and easy to test.

---

## 6. Recursion

### Concept Definition
Defining a function in terms of itself to perform iteration.

### Code Evidence (`app/Main.hs`)
```haskell
gameLoop :: GameState -> IO ()
gameLoop state = do
    -- ... logic ...
    case updateGame state act of
        Left err -> do
            putStrLn $ "[== FAILED ==] " ++ err
            gameLoop state  -- Recursive call with SAME state
        Right newState -> do
            putStrLn "[==== OK ====] "
            gameLoop newState -- Recursive call with NEW state
```

### Detailed Analysis
-   **The Loop**: Instead of a `while(true)` loop, `gameLoop` calls itself.
-   **State Transition**: The state is passed as an argument to the next iteration. This is how state is maintained over time in a purely functional application.

---

## 7. Partial Application

### Concept Definition
Providing fewer arguments than a function expects to create a new function.

### Code Evidence (`src/Player.hs`)
```haskell
makePlayer :: Int -> Player
makePlayer pid = Player pid emptyHand 0
```

### Detailed Analysis
-   **Constructor Usage**: `Player` is a constructor that takes 3 arguments: `Int`, `Hand`, and `Int`.
-   **`makePlayer`**: This function partially applies the `Player` constructor with `emptyHand` and `0` (score), leaving only the `pid` (Player ID) to be supplied. This simplifies player creation.
