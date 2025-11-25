# Haskell Type Signatures

## Overview

Type signatures in Haskell are written on the line immediately before the function definition. They are optional but highly recommended for clarity and type safety.

## Example from the Surpassing Problem

```haskell
msc :: Ord a => [a] -> Int    -- Type signature
msc xs = maximum [scount z zs | z : zs <- tails xs]  -- Function definition
```

## Anatomy of a Type Signature

### Basic Structure

```haskell
functionName :: Type1 -> Type2 -> ReturnType
```

### Breaking Down `msc :: Ord a => [a] -> Int`

| Component | Meaning |
|-----------|---------|
| `msc` | Function name |
| `::` | "has type" (read as "has type") |
| `Ord a =>` | **Type constraint**: `a` must be an orderable type |
| `[a]` | Input: a list of elements of type `a` |
| `->` | Function arrow (separates parameters and return type) |
| `Int` | Return type: an integer |

**Complete reading:** 

> "The function `msc` has type: for any type `a` that is orderable, it takes a list of `a` and returns an `Int`"

## Type Constraints

### What is `Ord a =>`?

The `Ord a =>` part is a **type constraint** (also called a "type class constraint"). It restricts what types can be used for `a`.

- **`Ord`** is a type class that requires comparison operations: `<`, `<=`, `>`, `>=`, `==`, `/=`
- **`a`** is a type variable (like a generic in other languages)
- **`=>`** separates constraints from the actual type

### Why is `Ord` needed here?

Because the implementation uses `scount`, which contains:

```haskell
scount x xs = length (filter (x <) xs)
                              ^^^
                        Uses comparison!
```

The `<` operator requires the type to be orderable.

## Common Type Classes

| Type Class | Capability | Examples |
|------------|-----------|----------|
| `Eq` | Equality comparison (`==`, `/=`) | Most types |
| `Ord` | Ordering comparison (`<`, `>`, etc.) | Numbers, characters, strings |
| `Show` | Convert to string | Most types |
| `Read` | Parse from string | Most basic types |
| `Num` | Numeric operations | `Int`, `Integer`, `Double`, `Float` |

## More Examples

### Simple Type Signatures

```haskell
-- No constraints
double :: Int -> Int
double x = x * 2

-- With Num constraint
add :: Num a => a -> a -> a
add x y = x + y

-- Multiple parameters
concat :: [a] -> [a] -> [a]
concat xs ys = xs ++ ys
```

### Multiple Constraints

```haskell
-- Multiple type constraints
display :: (Show a, Ord a) => a -> a -> String
display x y = if x < y 
              then show x ++ " is less than " ++ show y
              else show x ++ " is greater than or equal to " ++ show y
```

### Polymorphic Types

```haskell
-- Works with any type
length :: [a] -> Int

-- Type variable 'a' can be anything
head :: [a] -> a

-- Multiple type variables
map :: (a -> b) -> [a] -> [b]
```

## Type Inference

Haskell can **infer** types automatically, so type signatures are optional:

```haskell
-- Without type signature (Haskell infers the type)
msc xs = maximum [scount z zs | z : zs <- tails xs]

-- With type signature (explicit and clearer)
msc :: Ord a => [a] -> Int
msc xs = maximum [scount z zs | z : zs <- tails xs]
```

### Benefits of Explicit Type Signatures

1. **Documentation** - Makes code easier to understand
2. **Error Detection** - Catches type errors earlier
3. **Compiler Hints** - Helps produce better error messages
4. **Intention** - Shows what you meant, not what you wrote

## Best Practice

Always write type signatures for top-level functions. It's considered good Haskell style and makes your code more maintainable.

```haskell
-- ✅ Good
factorial :: Integer -> Integer
factorial n = product [1..n]

-- ❌ Works, but not recommended
factorial n = product [1..n]
```
