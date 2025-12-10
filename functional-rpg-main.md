# Functional Programming Concepts in Functional RPG

This document provides a thorough analysis of the functional programming concepts implemented in the `functional-rpg-main` project. This project uses the **Miso** framework (a Haskell implementation of the Elm Architecture) to build a web-based RPG game.

---

## 1. Algebraic Data Types (ADTs)

### Concept Definition
ADTs allow us to model data by combining other types (Product Types) or choosing between types (Sum Types). They are fundamental for representing the state and domain logic of the game.

### Code Evidence (`app/Models.hs`)
```haskell
-- Sum Type: Represents the different states of a story event
data Event
  = Dialog String String 
  | Choice String String String Scenario String Scenario
  | CombatEvent (Combat Stat) Scenario Scenario
  deriving (Show, Eq)

-- Recursive Sum Type: Represents the combat entities
data Combat a 
  = Player a
  | Enemy a
  | Corpse a
  | Combat (Combat a) [Combat a] -- Recursive definition
  deriving (Show, Eq)
```

### Detailed Analysis
-   **`Event` (Sum Type)**: This type models the "story engine". At any point, the game is either showing a `Dialog`, presenting a `Choice`, or running a `CombatEvent`. The compiler ensures we handle all these cases when rendering the view.
-   **`Combat a` (Recursive Sum Type)**: This is a sophisticated data structure.
    -   It is **polymorphic** (`a`), meaning it can hold any type of data (in this game, it holds `Stat`).
    -   It is **recursive**: The `Combat` constructor holds a `Combat a` (the player) and a list of `[Combat a]` (the enemies). This creates a tree-like structure to represent the entire battlefield.
    -   **Why it's used**: It allows treating `Player`, `Enemy`, and `Corpse` uniformly as "Combat Entities" while distinguishing their roles.

---

## 2. Custom Monads

### Concept Definition
A **Monad** is a design pattern for sequencing computations. While we often use standard monads like `IO` or `Maybe`, defining a **custom Monad** instance allows us to define specific behaviors for our own data types.

### Code Evidence (`app/Models.hs`)
```haskell
instance Monad Combat where
  Player a >>= f = f a
  Enemy a >>= f = f a
  Corpse a >>= f = f a
  Combat player enemies >>= f = 
    Combat (player >>= f) (fmap (>>= f) enemies)
```

### Detailed Analysis
-   **The Custom Instance**: The project defines `Monad` for the `Combat` type.
-   **How `>>=` works here**:
    -   For leaf nodes (`Player`, `Enemy`, `Corpse`), it simply applies the function `f`.
    -   For the container node (`Combat`), it **recursively** applies the bind operation to the player and all enemies.
-   **Why it's used**: This allows "broadcasting" an operation to every entity in the combat.
    -   Example usage in `PerformAttack`:
        ```haskell
        newCombatStatus = currentStatus >>= (attack targetName selectedMove)
        ```
    -   Here, `attack` is a function that takes a `Stat` and returns a `Combat Stat`. By using `>>=`, the code automatically applies this attack logic to *every* entity in the `currentStatus` structure (Player and all Enemies), without needing manual loops or traversal logic. The Monad handles the traversal.

---

## 3. The Elm Architecture (FRP)

### Concept Definition
Functional Reactive Programming (FRP) in this context refers to the **Model-View-Update** architecture (popularized by Elm). It relies on:
1.  **Model**: Immutable state.
2.  **View**: Pure function `Model -> Html`.
3.  **Update**: Pure function `Action -> Model -> Model`.

### Code Evidence (`app/Main.hs` & `app/Models.hs`)
```haskell
-- The Update Function
updateModel :: Action -> Effect ROOT Model Action
updateModel action = do
  model <- get
  case action of
    Next -> ...
    InitiateCombat -> ...

-- The View Function
viewModel :: Model -> View Model Action
viewModel m = ...
```

### Detailed Analysis
-   **Immutability**: The `Model` is never modified in place. `updateModel` always returns a *new* `Model`.
-   **Unidirectional Data Flow**:
    1.  The user clicks a button in the View.
    2.  This triggers an `Action` (e.g., `Choose "Left"`).
    3.  `updateModel` receives the `Action` and the current `Model`.
    4.  It calculates the new `Model`.
    5.  `viewModel` renders the new `Model`.
-   **Why it's used**: This makes the application state predictable and easy to debug. There are no hidden side effects changing the state from random places.

---

## 4. Lenses

### Concept Definition
**Lenses** are functional getters and setters. They allow accessing and updating deeply nested fields in immutable data structures without writing boilerplate code.

### Code Evidence (`app/Models.hs`)
```haskell
-- Lens Definition
combatInfo :: Lens Model String
combatInfo = lens _combatInfo $ \record field -> record { _combatInfo = field }

-- Usage in Update
newModel = 
  model
    & Lens.set combatInfo msg
    & Lens.set isPlayerTurn False
```

### Detailed Analysis
-   **The Problem**: In functional programming, updating a nested field `d` inside `c` inside `b` inside `a` usually requires unpacking and repacking all layers: `a { b = b { c = c { d = newValue } } }`.
-   **The Solution**: Lenses allow us to say `Lens.set combatInfo msg`.
-   **Composition**: The `&` operator allows chaining updates. The code above updates `combatInfo` AND `isPlayerTurn` in a single expression, returning the final modified model.

---

## 5. Recursion

### Concept Definition
Recursion is used for iteration and processing recursive data structures.

### Code Evidence 1: List Processing (`app/Models.hs`)
```haskell
selectRandomly :: Double -> [a] -> a
selectRandomly num (x:xs)
  | num - 1.0 <= 0.0 = x
  | otherwise = selectRandomly (num - 1.0) xs 
```

### Detailed Analysis
-   **Logic**: This function picks an element from a list based on a number. It recursively subtracts 1.0 from `num` and moves to the tail of the list (`xs`) until `num` drops below zero.
-   **Why it's used**: To implement weighted random selection or simple index-based selection without mutable counters.

### Code Evidence 2: Turn Order Management (`app/Models.hs`)
```haskell
cycleTillMatch :: (Combat Stat) -> [Combat Stat] -> [Combat Stat]
cycleTillMatch target (x:xs)
  | nameMatches target x = x:xs
  | otherwise = cycleTillMatch target (xs ++ [x])
```

### Detailed Analysis
-   **Logic**: This rotates the turn order list until a specific entity (`target`) is at the head of the list.
-   **Recursion**: If the head `x` is not the target, it moves `x` to the end (`xs ++ [x]`) and calls itself again.

---

## 6. Higher-Order Functions (HOF)

### Concept Definition
Functions that take functions as input or return them.

### Code Evidence (`app/Models.hs`)
```haskell
getMultiplier :: String -> [StatusEffect] -> Double
getMultiplier target statuses =
  foldl checkMultiplier 1.0 statuses
  where
    checkMultiplier total (DamageStatus _ aType multiplier) ...
```

### Detailed Analysis
-   **The HOF**: `foldl` (fold left).
-   **The Logic**: It iterates over a list of `StatusEffect`s to calculate a final damage multiplier.
-   **The Argument**: `checkMultiplier` is the accumulator function passed to `foldl`. It takes the current `total` and the next status, returning the new total.
-   **Why it's used**: It abstracts the pattern of "accumulating a value from a list".

---

## 7. Pattern Matching

### Concept Definition
Checking values against patterns to choose code paths and deconstruct data.

### Code Evidence (`app/Views.hs`)
```haskell
chooseSection :: Model -> [View Model Action]
chooseSection m = 
  case _event m of
    Dialog speaker message -> ...
    Choice speaker message option1 _ option2 _ -> ...
    CombatEvent _ _ _ -> ...
```

### Detailed Analysis
-   **Deconstruction**: The `case` statement matches the `Event` inside the model.
    -   `Dialog speaker message`: Extracts the `speaker` and `message` strings directly.
    -   `Choice ...`: Extracts the options and messages.
-   **Control Flow**: This determines which UI component to render (a dialog box, a choice menu, or the combat screen). It guarantees that the UI always matches the current state of the story.
