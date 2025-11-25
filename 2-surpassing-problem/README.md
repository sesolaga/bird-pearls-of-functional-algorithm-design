# Surpassing Problem - Haskell Syntax Guide

## Overview

This guide explains the syntax used in the surpassing problem solution:

```haskell
msc xs = maximum [scount z zs | z : zs <- tails xs]
```

## Key Syntax Elements

### 1. Pipe `|` - List Comprehension Separator

The pipe `|` separates the **output expression** (left side) from the **generator and filters** (right side) in a list comprehension.

**General form:** `[expression | generator, filter, ...]`

In the example above:
- **Left of `|`**: `scount z zs` - this is what gets computed for each element
- **Right of `|`**: `z : zs <- tails xs` - this generates the values

Think of it as "such that" or "where". You can read it as: 

> "Generate `scount z zs` for all `z : zs` drawn from `tails xs`"

### 2. Arrow `<-` - Generator

The `<-` is a **generator** that draws elements from a list.

**General form:** `pattern <- list`

In the example: `z : zs <- tails xs`
- `z : zs` is a **pattern** that splits each list into head `z` and tail `zs`
- `tails xs` is the list being iterated over
- This means: "for each non-empty list from `tails xs`, bind its head to `z` and its tail to `zs`"

## Complete Expression Explained

```haskell
msc xs = maximum [scount z zs | z : zs <- tails xs]
```

**Reads as:** 

> "The maximum surpassing count is the maximum of all `scount z zs` values, where `z` and `zs` are the head and tail of each non-empty suffix of `xs`"

**Equivalent to (using higher-order functions):**

```haskell
msc xs = maximum (map (\(z:zs) -> scount z zs) (filter (not . null) (tails xs)))
```

The list comprehension syntax is much more readable!

## Examples

### Simple List Comprehension Examples

```haskell
-- Square all numbers from 1 to 5
[x^2 | x <- [1..5]]
-- Result: [1,4,9,16,25]

-- Filter even numbers and double them
[x*2 | x <- [1..10], even x]
-- Result: [4,8,12,16,20]

-- Pattern matching in generator
[a + b | (a, b) <- [(1,2), (3,4), (5,6)]]
-- Result: [3,7,11]
```

### Multiple Generators

```haskell
-- Cartesian product
[(x,y) | x <- [1,2,3], y <- ['a','b']]
-- Result: [(1,'a'),(1,'b'),(2,'a'),(2,'b'),(3,'a'),(3,'b')]
```
