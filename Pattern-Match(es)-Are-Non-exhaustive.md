# Pattern Match(es) Are Non-exhaustive

TODO: short summary

## Description

TODO

## Glossary

TODO: add links

* Pattern
* Pattern Match
* Exhaustive Pattern Match

## Examples

### Binary Tree Insertion (Non-exhaustive Guards)

See https://github.com/haskell/error-messages/issues/20

#### Code

```haskell
data Tree = Leaf | Node Int Tree Tree
  deriving (Eq, Show, Read, Ord)

insert :: Int -> Tree -> Tree
insert n Leaf = Node n Leaf Leaf
insert n tree@(Node num lt rt)
                    | n < num  = Node num (insert n lt) rt
                    | n > num  = Node num lt (insert n rt)
                    | n == num = tree
```

#### Message

```
Test.hs:5:1: warning: [-Wincomplete-patterns]
    Pattern match(es) are non-exhaustive
    In an equation for ‘insert’:
        Patterns not matched:
            _ (Node _ Leaf Leaf)
            _ (Node _ Leaf (Node _ _ _))
            _ (Node _ (Node _ _ _) Leaf)
            _ (Node _ (Node _ _ _) (Node _ _ _))
  |
5 | insert n Leaf = Node n Leaf Leaf
  | ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^...
```

#### Problem

The underlying problem is that GHC cannot determine that the guards in the `_ (Node _ _ _)` case are exhaustive. The `<`, `>`, and `==` operators are not built into the language, so GHC knows relatively little about them. Additionally, these operators can be overloaded by the user and there is no official requirement that they must be exhaustive in this way.

#### Solutions

##### Change the last guard to `otherwise`

```haskell
data Tree = Leaf | Node Int Tree Tree
  deriving (Eq, Show, Read, Ord)

insert :: Int -> Tree -> Tree
insert n Leaf = Node n Leaf Leaf
insert n tree@(Node num lt rt)
                    | n < num  = Node num (insert n lt) rt
                    | n > num  = Node num lt (insert n rt)
                    | otherwise = tree
```

The `otherwise` variable is always equal to `True`, so GHC knows that the `otherwise` guard will always succeed and thus all cases are handled.

##### Use the Compare Function

```haskell
data Tree = Leaf | Node Int Tree Tree
  deriving (Eq, Show, Read, Ord)

insert :: Int -> Tree -> Tree
insert n Leaf = Node n Leaf Leaf
insert n tree@(Node num lt rt) = case compare n num of
  LT -> Node num (insert n lt) rt
  GT -> Node num lt (insert n rt)
  EQ -> tree
```

Be careful to write the cases in the right order, `LT`, `GT` and `EQ` should be in the places where `<`, `>`, and `==` were respectively.

The `compare` function guarantees that its output will always be one of the three values: `LT`, `GT` or `EQ`, so GHC now knows that all these cases are handled.