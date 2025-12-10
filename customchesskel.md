# Functional Programming Concepts in CustomChessKell

This document provides a deep, thorough analysis of the functional programming concepts implemented in the `customchesskell` project. It is designed to help you identify, explain, and justify the usage of these concepts in the codebase.

---

## 1. Algebraic Data Types (ADTs)

### Concept Definition
An **Algebraic Data Type** is a type formed by combining other types. There are two main kinds:
1.  **Product Types**: A combination of types (like a struct or tuple). You have "this AND that".
2.  **Sum Types**: A choice between different types (like a tagged union or enum). You have "this OR that".

### Code Evidence (`src/Types.hs`)
```haskell
data MoveRule
  = Step Position  -- Constructor 1: Holds a Position
  | Jump Position  -- Constructor 2: Holds a Position
  | Slide Position -- Constructor 3: Holds a Position
  deriving (Show, Generic)
```

### Detailed Analysis
-   **Why is this an ADT?**
    The `MoveRule` type is a **Sum Type**. It defines a closed set of possibilities. A value of type `MoveRule` *must* be constructed using one of the three constructors: `Step`, `Jump`, or `Slide`.
-   **How it works in the code:**
    Each constructor takes a `Position` as a parameter (payload).
    -   `Step (Pos 1 0)` is a valid `MoveRule`.
    -   `Slide (Pos 1 1)` is a valid `MoveRule`.
    This is different from an OOP interface or Enum because the constructors can hold data (the `Position`), and the type system guarantees that these are the *only* possible shapes a `MoveRule` can take.

---

## 2. Pattern Matching

### Concept Definition
**Pattern Matching** is a mechanism for checking a value against a specific pattern. It allows you to deconstruct data structures (like ADTs) into their constituent parts. It is often used as a more powerful alternative to `if-else` or `switch` statements.

### Code Evidence (`src/RuleEngine.hs`)
```haskell
evalMove rule = case rule of
  Step offset  -> evalStep (applySign offset)
  Jump offset  -> evalJump (applySign offset)
  Slide direction -> evalSlide (applySign direction)
```

### Detailed Analysis
-   **The Mechanism:**
    The `case rule of` expression inspects the runtime value of `rule`.
-   **Deconstruction:**
    Look at the line: `Step offset -> ...`.
    -   It checks: "Is `rule` created with the `Step` constructor?"
    -   It binds: If yes, it extracts the data inside `Step` and assigns it to the variable `offset`.
    -   This `offset` variable is now available for use on the right-hand side of the arrow (`->`).
-   **Why this is crucial:**
    This ensures type safety. We don't need to ask `rule.getType() == "Step"`. We match the structure directly. If we added a `Teleport` constructor to `MoveRule` but didn't add a case here, the Haskell compiler would throw a "Non-exhaustive patterns" warning, preventing runtime errors.

---

## 3. Recursion

### Concept Definition
**Recursion** is a method where the solution to a problem depends on solutions to smaller instances of the same problem. In functional programming, recursion is the primary way to perform repetitive tasks (iteration), replacing `for` and `while` loops.

### Code Evidence (`src/RuleEngine.hs`)
```haskell
evalSlide direction =
  let
    walk (nextPos:remaining)
      | not (isPosOnBoard size nextPos) = [] -- Base Case 1: Off board
      | otherwise = case Map.lookup nextPos board of
          Nothing -> nextPos : walk remaining -- Recursive Step
          Just p -> if pColor p == pColor (board Map.! fromPos)
                    then [] -- Base Case 2: Blocked by friend
                    else [nextPos] -- Base Case 3: Capture enemy
  in
    walk path
```

### Detailed Analysis
-   **The Iteration Logic:**
    The function `walk` is defined to process a list of positions (`path`).
-   **Base Cases (Stopping Conditions):**
    1.  `not (isPosOnBoard ...)`: If the square is off the board, return empty list `[]`. The loop stops.
    2.  `Just p` (Occupied): If we hit a piece, we stop (either returning `[]` or `[nextPos]`).
-   **The Recursive Step (Looping):**
    `nextPos : walk remaining`
    -   This means: "Take the current valid position `nextPos`, add it to the list, and then **call `walk` again** with the rest of the path (`remaining`)."
    -   This effectively acts like `continue` in a loop, moving to the next iteration.

---

## 4. List Comprehension

### Concept Definition
**List Comprehension** is a syntactic sugar for defining a new list based on an existing list. It combines mapping (transformation) and filtering in a mathematical set-builder notation: `[ output | input <- source, condition ]`.

### Code Evidence (`src/RuleEngine.hs`)
```haskell
let path = tail [ fromPos `add` (direction `scale` n) | n <- [0..] ]
```

### Detailed Analysis
-   **The Generator (`n <- [0..]`):**
    This part says "Draw `n` from the list `[0, 1, 2, 3, ...]`.
    *Note: `[0..]` is an infinite list. This relies on Haskell's Lazy Evaluation.*
-   **The Transformation (`fromPos ...`):**
    For every `n`, calculate a new position: `fromPos + (direction * n)`.
-   **The Result:**
    This creates a list of positions extending infinitely in one direction: `[Pos(1,1), Pos(2,2), Pos(3,3)...]`.
-   **Why use it?**
    It replaces a complex loop that would manually increment a counter and calculate coordinates. It declaratively states *what* the list is, rather than *how* to build it.

---

## 5. Higher-Order Functions (HOF)

### Concept Definition
A **Higher-Order Function** is a function that does at least one of the following:
1.  Takes one or more functions as arguments.
2.  Returns a function as its result.

### Code Evidence 1: Taking a Function as Argument (`src/RuleEngine.hs`)
```haskell
concatMap evalMove moveRules
```

### Detailed Analysis
-   **The HOF:** `concatMap`
-   **The Argument:** `evalMove`
-   **Is `evalMove` really a function?**
    Yes. Look at its definition in the same file:
    `evalMove :: MoveRule -> [Position]`
    It takes a `MoveRule` and returns a list of `Position`s.
-   **How `concatMap` uses it:**
    `concatMap` has the signature: `(a -> [b]) -> [a] -> [b]`.
    1.  It takes the function `evalMove` (which is `a -> [b]`).
    2.  It takes the list `moveRules` (which is `[a]`).
    3.  It applies `evalMove` to every item in `moveRules`.
    4.  It flattens the resulting list of lists into a single list.
-   **Why use HOF here?**
    It abstracts away the control flow. We don't write a loop to iterate over `moveRules`. We just tell `concatMap`: "Here is the logic (`evalMove`) to apply to each element."

### Code Evidence 2: Returning a Function (Currying) (`src/RuleEngine.hs`)
```haskell
whitePieces = map (createPiece White) entries
```

### Detailed Analysis
-   **The HOF:** `map`
-   **The Argument:** `(createPiece White)`
-   **Is `(createPiece White)` a function?**
    Yes.
    -   The definition of `createPiece` is:
        `createPiece :: Color -> FormationEntry -> (Position, Piece)`
    -   It takes two arguments.
    -   By supplying only the first argument (`White`), we get back a **new function** waiting for the second argument.
    -   The type of `(createPiece White)` is:
        `FormationEntry -> (Position, Piece)`
-   **How `map` uses it:**
    `map` expects a function of type `(a -> b)`.
    `entries` is a list of `FormationEntry`.
    Therefore, `map` needs a function that takes a `FormationEntry`.
    `(createPiece White)` is exactly that function.

---

## 6. Currying and Partial Application

### Concept Definition
-   **Currying**: The technique where a function with multiple arguments is transformed into a sequence of functions, each with a single argument. In Haskell, all functions are curried by default.
-   **Partial Application**: The process of fixing a number of arguments to a function, producing another function of smaller arity (taking fewer arguments).

### Code Evidence (`src/RuleEngine.hs`)
```haskell
-- Definition
createPiece :: Color -> FormationEntry -> (Position, Piece)

-- Usage
whitePieces = map (createPiece White) entries
```

### Detailed Analysis
-   **The Concept in Action:**
    We never explicitly defined a function `createWhitePiece`. We created it on the fly using partial application.
-   **Step-by-Step:**
    1.  `createPiece` is a function that takes a `Color`.
    2.  It returns a function that takes a `FormationEntry`.
    3.  It returns a `(Position, Piece)`.
    4.  By calling `createPiece White`, we "fixed" the `Color` argument.
    5.  The result is a specialized function that only knows how to create White pieces.
-   **Why it's powerful:**
    It allows us to reuse general logic (`createPiece`) in specific contexts (`map`) without writing boilerplate wrapper functions (lambdas).

---

## 7. Monads

### Concept Definition
A **Monad** is a design pattern used to handle program-wide concerns (like side effects, error handling, or state) in a clean, functional way. It provides a standard interface (`bind` or `>>=`) to sequence computations.

### Code Evidence 1: The `Either` Monad for Error Handling (`src/Validator.hs`)
```haskell
validateRuleSet :: RuleSet -> Either String RuleSet
validateRuleSet rs = do
  validatePieceNames pieceDefs formationEntries
  validateFormationPositions boardSize formationEntries
  -- ...
  return rs
```

### Detailed Analysis
-   **The Monad:** `Either String`
    -   `Left String`: Represents failure (an error message).
    -   `Right a`: Represents success (the value).
-   **The `do` notation:**
    This is syntactic sugar for chaining operations.
    -   Line 1: `validatePieceNames ...` returns `Either String ()`.
    -   Line 2: `validateFormationPositions ...` returns `Either String ()`.
-   **How it works (The "Why"):**
    Under the hood, the `Either` monad implements the `>>=` (bind) operator.
    -   If `validatePieceNames` returns `Left "Error"`, the chain **stops immediately**. The entire function returns `Left "Error"`.
    -   If it returns `Right ()`, the chain **continues** to the next line.
    -   **Benefit:** We don't have to write:
        ```haskell
        case validatePieceNames ... of
          Left err -> Left err
          Right _ -> case validateFormationPositions ... of
             Left err -> Left err
             ...
        ```
        The Monad handles the "short-circuiting" logic for us.

### Code Evidence 2: The `IO` Monad for Side Effects (`app/Main.hs`)
```haskell
main :: IO ()
main = do
  putStrLn "--- CustomChessKell ---"
  rulesFile <- getLine
  eRuleSet <- Yaml.decodeFileEither rulesFile
```

### Detailed Analysis
-   **The Monad:** `IO`
    -   Haskell is pure; functions cannot change the world state. `IO` is a type that represents "an action that will affect the world".
-   **Sequencing Actions:**
    -   `putStrLn` is an action that prints text.
    -   `getLine` is an action that reads text.
-   **Variable Binding (`<-`):**
    -   `rulesFile <- getLine`
    -   `getLine` has type `IO String`. It is an *action* that produces a String.
    -   The `<-` operator extracts that `String` from the `IO` context so we can use it in the variable `rulesFile`.
    -   We cannot use `rulesFile` outside of the `do` block because it is "tainted" by IO. This forces us to keep side effects contained.
