# Functional Programming Concepts in Mahjong Analyzer

This document provides a thorough analysis of the functional programming concepts implemented in the `mahjong-analyzer-main` project. This project is a library for calculating Japanese Mahjong (Riichi Mahjong) hands, including shanten (tiles away from winning), agari (winning state), and scoring.

---

## 1. Algebraic Data Types (ADTs)

### Concept Definition
ADTs allow us to model the domain precisely by combining types (Product Types) or defining exclusive choices (Sum Types).

### Code Evidence (`src/Hand.hs`)
```haskell
-- Sum Type: Represents the four suits in Mahjong
data Suit = Manzu | Pinzu | Souzu | Honor
    deriving (Show, Eq, Ord, Enum, Bounded)

-- Product Type: A Tile consists of a Suit AND a Number
data Tile = Tile {
    suitTile :: Suit
    , numberTile :: Int
} deriving (Eq)

-- Sum Type: A Meld is either a Sequence (1-2-3) OR a Triplet (1-1-1)
data Meld 
    = Sequence {meldTile :: Tile}
    | Triplet {meldTile :: Tile}
    deriving (Eq)

-- Sum Type: Represents the different winning hand structures
data AgariHand 
    = Standard [KMeld] Pair  -- Standard hand: 4 Melds + 1 Pair
    | Chiitoi [Pair]         -- Seven Pairs
    | Kokushi Hand           -- Thirteen Orphans
    deriving (Eq, Show)
```

### Detailed Analysis
-   **`Suit` & `Tile`**: These types ensure that a tile is always valid. You cannot have a tile with an undefined suit.
-   **`Meld`**: This Sum Type captures the rules of Mahjong groups. A group is *either* a run of three consecutive numbers (`Sequence`) *or* three identical tiles (`Triplet`).
-   **`AgariHand`**: This is crucial for the scoring logic. Mahjong has three distinct winning patterns. By modeling them as a Sum Type, the scoring functions (`ScoreCalculator.hs`) can pattern match on `AgariHand` to apply the correct scoring formula for each type (e.g., Chiitoi has a fixed score calculation different from Standard).

---

## 2. Pattern Matching

### Concept Definition
Pattern matching allows deconstructing data types to execute logic based on their shape.

### Code Evidence (`src/AgariCheck.hs`)
```haskell
checkMeld :: HandCount -> Int -> Bool
checkMeld hc meldToFind
    | meldToFind == 0 = Map.null hc
    | otherwise =
        case Map.minViewWithKey hc of
            Nothing -> False
            Just ((firstTile, count), _) ->
                -- Logic to try forming triplets or sequences
```

### Detailed Analysis
-   **`case Map.minViewWithKey hc of`**: This matches on the result of looking up the minimum key in the map.
    -   `Nothing`: The map is empty.
    -   `Just ((firstTile, count), _)`: The map is not empty. It extracts the `firstTile` and its `count` directly.
-   **Why it's used**: It replaces imperative checks like `if (map.isEmpty())`. It forces the code to handle both the empty and non-empty cases, preventing null pointer exceptions or index out of bounds errors.

---

## 3. Recursion

### Concept Definition
Recursion is the primary method for iteration and solving problems that can be broken down into smaller, self-similar subproblems.

### Code Evidence (`src/AgariCheck.hs`)
```haskell
checkMeld :: HandCount -> Int -> Bool
checkMeld hc meldToFind
    | meldToFind == 0 = Map.null hc -- Base Case
    | otherwise =
        -- ... (logic to find a meld) ...
        let m = Triplet firstTile
            hc' = removeTriplet m hc 
        in checkMeld hc' (meldToFind - 1) -- Recursive Step
```

### Detailed Analysis
-   **The Problem**: We need to find if the hand contains `N` melds (usually 4).
-   **The Recursive Solution**:
    1.  **Base Case**: If `meldToFind` is 0, we check if the hand is empty (`Map.null hc`). If yes, we succeeded.
    2.  **Recursive Step**: We try to find *one* meld (e.g., a Triplet). If found, we remove it from the hand (`hc'`) and recursively call `checkMeld` asking for `meldToFind - 1`.
-   **Backtracking**: The function actually tries both `tryTriplet` and `trySequence` (via logical OR `||`). If the recursive call in `tryTriplet` returns `False`, it backtracks and tries `trySequence`. This implements a depth-first search for a valid hand configuration.

---

## 4. List Comprehension

### Concept Definition
A concise syntax for creating lists by filtering and transforming other lists.

### Code Evidence (`src/ShantenCalculate.hs`)
```haskell
stepResults =
  [ shantenSuitTileFirst (rm hand) (addResult result dl)
  | (ok, rm, dl) <- cases
  , ok t hand ]
```

### Detailed Analysis
-   **The Generator**: `(ok, rm, dl) <- cases` iterates over a list of possible moves (remove pair, remove triplet, etc.).
-   **The Filter**: `, ok t hand` checks if the move is valid for the current tile `t` in the `hand`.
-   **The Transformation**: `shantenSuitTileFirst ...` recursively calculates the result for the valid move.
-   **Why it's used**: It elegantly expresses "Try all valid moves and collect their results" in a single, readable expression, replacing a nested loop with `if` statements.

---

## 5. Higher-Order Functions (HOF)

### Concept Definition
Functions that take functions as arguments or return them.

### Code Evidence 1: `foldl'` (`src/AgariCheck.hs`)
```haskell
removeTriplet :: Meld -> HandCount -> HandCount
removeTriplet (Triplet tile) handCount = 
    let tilesToAdjust = replicate 3 tile
    in foldl' (flip removeOneTile) handCount tilesToAdjust
```

### Detailed Analysis
-   **The HOF**: `foldl'` (strict left fold).
-   **The Argument**: `(flip removeOneTile)` is a function passed to `foldl'`.
-   **Why it's used**: To remove 3 identical tiles from the map. Instead of writing a loop that calls `removeOneTile` three times, `foldl'` applies the removal function sequentially to the accumulator (`handCount`) for each item in `tilesToAdjust`.

### Code Evidence 2: `maximumBy` (`src/ShantenCalculate.hs`)
```haskell
maximumBy (comparing compResult) (fallback : stepResults)
```

### Detailed Analysis
-   **The HOF**: `maximumBy`.
-   **The Argument**: `comparing compResult`.
    -   `compResult` is a function that calculates a numeric score for a result.
    -   `comparing` takes this function and returns a comparison function `(a -> a -> Ordering)`.
-   **Why it's used**: To find the "best" result (closest to winning) from a list of possible outcomes. It abstracts the logic of "finding the max based on a custom criteria".

---

## 6. Currying and Partial Application

### Concept Definition
-   **Currying**: Functions take arguments one by one.
-   **Partial Application**: Providing fewer arguments than a function expects to create a new function.

### Code Evidence (`src/AgariCheck.hs`)
```haskell
foldl' (flip removeOneTile) handCount tilesToAdjust
```

### Detailed Analysis
-   **`removeOneTile`**: Type is `Tile -> HandCount -> HandCount`.
-   **`flip removeOneTile`**:
    -   `flip` swaps the first two arguments.
    -   Result type: `HandCount -> Tile -> HandCount`.
-   **Usage in `foldl'`**: `foldl'` expects a function `(acc -> item -> acc)`.
    -   `acc` is `HandCount`.
    -   `item` is `Tile`.
    -   `flip removeOneTile` matches this signature perfectly.
    -   We didn't need to write a lambda `(\hc t -> removeOneTile t hc)`. We composed existing functions to create the one we needed.

---

## 7. Monads

### Concept Definition
A structure for sequencing computations with context.

### Code Evidence (`src/ScoreCalculator.hs`)
```haskell
testScore :: HandContext -> String -> Either String Int
testScore ctx str = do
    hand <- parseHand str
    let hc = handToCount hand
    -- ...
```

### Detailed Analysis
-   **The Monad**: `Either String`.
    -   `Left String`: Represents an error (e.g., "Invalid hand string").
    -   `Right Int`: Represents the calculated score.
-   **The `do` notation**:
    -   `hand <- parseHand str`: `parseHand` returns `Either String Hand`.
    -   If `parseHand` fails (`Left`), the whole `testScore` function immediately returns that `Left`.
    -   If it succeeds (`Right`), the value is bound to `hand`, and execution continues.
-   **Why it's used**: To handle errors gracefully without throwing exceptions. It ensures that scoring logic is only attempted if the input string was successfully parsed.
