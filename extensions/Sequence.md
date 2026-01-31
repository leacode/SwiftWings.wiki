# Sequence Extensions

**Source**: `Sources/Extensions/Foundation/Sequence/Sequence+Extensions.swift`

**Tests**: `Tests/Extensions/Sequence`

## `Sequence.unique()`
- Available when `Element: Hashable`.
- Iterates through the sequence while tracking previously-seen values in a `Set`, ensuring only the first occurrence of each element is kept.
- Maintains the order of the original sequence.

## Example
```swift
let values = ["a", "b", "a", "c", "b"]
print(values.unique()) // ["a", "b", "c"]
```
