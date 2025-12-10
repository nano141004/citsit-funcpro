# Functional Programming Concepts in Capsa Backend

This document provides a thorough analysis of the functional programming concepts implemented in the `capsa-be-main` project. This project implements the backend logic for a Capsa (Big Two) card game using Haskell.

---

## 1. Algebraic Data Types (ADTs)

### Concept Definition
ADTs allow us to model data by combining other types (Product Types) or choosing between types (Sum Types). They are fundamental for representing the state and domain logic of the game.

### Code Evidence (`src/CardRepresentation.hs` & `src/GameTypes.hs`)
```haskell
-- Sum Type: Represents the four suits
data Suit = Diamond | Club | Heart | Spade
  deriving (Eq, Ord, Show, Enum, Bounded, Generic)

-- Sum Type: Represents the card ranks
data Rank = Three | Four | Five | Six | Seven | Eight | Nine | Ten 
          | Jack | Queen | King | Ace | Two
  deriving (Eq, Ord, Show, Enum, Bounded, Generic)

-- Product Type: A Card consists of a Rank AND a Suit
data Card = Card { rank :: Rank, suit :: Suit }
  deriving (Eq, Show, Generic)

-- Sum Type: Represents the result of a validation
data ValidationResult a 
  = Valid a 
  | Invalid String
  deriving (Show, Eq)
```

### Detailed Analysis
-   **`Suit` & `Rank` (Sum Types)**: These types enumerate all possible values for a card's suit and rank. This ensures type safety; you cannot have a card with an invalid suit or rank.
-   **`Card` (Product Type)**: This combines `Rank` and `Suit` into a single entity.
-   **`ValidationResult` (Sum Type)**: This is a custom type similar to `Either`. It explicitly models the outcome of an operation as either successful (`Valid` with a value) or failed (`Invalid` with an error message). This is used to handle game rule validation without throwing exceptions.

---

## 2. Type Classes

### Concept Definition
Type classes define a set of functions that a type must implement. They allow for polymorphism (writing code that works for any type that implements the class).

### Code Evidence (`src/CardRepresentation.hs` & `src/GameTypes.hs`)
```haskell
-- Ord Instance for custom card ordering
instance Ord Card where
  compare = compareCards

-- Semigroup & Monoid for Score
instance Semigroup Score where
  Score a <> Score b = Score (a + b)

instance Monoid Score where
  mempty = Score 0
```

### Detailed Analysis
-   **`Ord Card`**: Capsa has a specific card ordering (3 is lowest, 2 is highest, suits also have order). By implementing the `Ord` type class, we can use standard functions like `sort`, `minimum`, and `maximum` on lists of `Card`s, and they will automatically respect the game's rules.
-   **`Monoid Score`**: This allows us to combine scores easily. `mempty` provides the starting score (0), and `<>` (from `Semigroup`) defines how to add scores together. This makes score aggregation elegant and consistent with mathematical properties.

---

## 3. Higher-Order Functions (HOF)

### Concept Definition
Functions that take other functions as arguments or return them as results.

### Code Evidence (`src/CardRepresentation.hs` & `src/GameLogic.hs`)
```haskell
-- Taking a function as argument (filter)
filterBySuit :: Suit -> [Card] -> [Card]
filterBySuit targetSuit = filter (\card -> suit card == targetSuit)

-- Returning a function (partial application)
diamondCards :: [Card] -> [Card]
diamondCards = filterBySuit Diamond
```

### Detailed Analysis
-   **`filter`**: This standard HOF is used extensively. In `filterBySuit`, it takes a lambda function `(\card -> suit card == targetSuit)` to select specific cards.
-   **`shuffleDeck`**: Uses `randomRIO` (which returns an IO action) and recursion. While not a classic HOF example in the list processing sense, it demonstrates functional control flow.
-   **`dealCardsFromDeck`**: Uses `map` (implicitly via list comprehension) to distribute cards to players.

---

## 4. Partial Application & Currying

### Concept Definition
-   **Currying**: Functions take arguments one by one.
-   **Partial Application**: Providing fewer arguments than a function expects to create a new function.

### Code Evidence (`src/GameLogic.hs`)
```haskell
-- Definition
dealNCards :: Int -> [Card] -> [Card]
dealNCards = take

-- Partial Application
deal13Cards :: [Card] -> [Card]
deal13Cards = dealNCards 13
```

### Detailed Analysis
-   **`dealNCards`**: This is just an alias for `take`, but it gives it a domain-specific name.
-   **`deal13Cards`**: This function is created by applying `13` to `dealNCards`. It "fixes" the first argument, resulting in a function that takes a list of cards and returns the first 13. This makes the code in `dealCardsFromDeck` cleaner and more readable.

---

## 5. List Comprehension

### Concept Definition
A concise syntax for creating lists based on existing lists.

### Code Evidence (`src/CardRepresentation.hs`)
```haskell
fullDeck :: [Card]
fullDeck = [Card r s | r <- [minBound..maxBound], s <- [minBound..maxBound]]
```

### Detailed Analysis
-   **Generating the Deck**: Instead of manually listing all 52 cards, this list comprehension generates them.
    -   `r <- [minBound..maxBound]`: Iterates through every `Rank`.
    -   `s <- [minBound..maxBound]`: Iterates through every `Suit`.
    -   `Card r s`: Constructs a card for each combination.
-   **Why it's used**: It's declarative and compact. It clearly expresses "A full deck consists of a Card for every rank and every suit".

---

## 6. Monads

### Concept Definition
A structure for sequencing computations with context.

### Code Evidence 1: `GameResult` Monad (`src/GameTypes.hs`)
```haskell
data GameResult a = GameResult { ... }

instance Monad GameResult where
  GameResult True _ x >>= f = f x
  GameResult False msg _ >>= _ = GameResult False msg undefined
```

### Detailed Analysis
-   **Context**: Success or Failure with a message.
-   **`>>=` (Bind)**:
    -   If the previous step succeeded (`True`), it passes the value `x` to the next function `f`.
    -   If it failed (`False`), it propagates the failure and the error message, skipping the rest of the computation.
-   **Usage**: This allows chaining game logic operations where any step might fail (e.g., "Play card" -> "Check rules" -> "Update state"). If "Check rules" fails, "Update state" never happens.

### Code Evidence 2: `STM` (Software Transactional Memory) (`src/GameState.hs`)
```haskell
addPlayerWithId :: GameStateVar -> PlayerId -> WS.Connection -> IO (Maybe PlayerNumber, Bool)
addPlayerWithId stateVar pid conn = atomically $ do
  state <- readTVar stateVar
  -- ... logic ...
  writeTVar stateVar newState
```

### Detailed Analysis
-   **Context**: Atomic state updates in a concurrent environment.
-   **`atomically`**: This block runs a transaction. If multiple threads try to update the game state at the same time, STM ensures consistency without manual locks.
-   **Why it's used**: Essential for a multiplayer game server where players connect and act simultaneously.

---

## 7. Recursion

### Concept Definition
Defining a function in terms of itself to perform iteration.

### Code Evidence (`src/GameLogic.hs`)
```haskell
shuffleDeck :: [Card] -> IO [Card]
shuffleDeck [] = return []
shuffleDeck [x] = return [x]
shuffleDeck xs = do
    randomIndex <- randomRIO (0, length xs - 1)
    let (before, item:after) = splitAt randomIndex xs
    rest <- shuffleDeck (before ++ after)
    return (item : rest)
```

### Detailed Analysis
-   **Base Cases**: Empty list or single-element list are already shuffled.
-   **Recursive Step**:
    1.  Pick a random card (`item`).
    2.  Remove it from the list.
    3.  Recursively shuffle the remaining cards (`rest`).
    4.  Put the random card at the front (`item : rest`).
-   **Why it's used**: To implement the Fisher-Yates shuffle algorithm in a functional way (though this implementation is $O(N^2)$ due to list concatenation, it illustrates the concept).

---

## 8. Pattern Matching

### Concept Definition
Checking values against patterns to choose code paths and deconstruct data.

### Code Evidence (`src/CardRepresentation.hs`)
```haskell
cardOrder :: Card -> Int
cardOrder (Card r s) = rankVal * 4 + suitVal
  where ...
```

### Detailed Analysis
-   **Deconstruction**: `(Card r s)` matches any `Card` value and extracts its `rank` into `r` and `suit` into `s`.
-   **Usage**: This allows `cardOrder` to calculate a unique integer value for every card based on its components, which is then used for sorting and comparison.
