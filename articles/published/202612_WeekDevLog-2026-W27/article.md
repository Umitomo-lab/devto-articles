---
title: Weekly Dev Log 2026-W27
published: False
description: Weekly learning log of iOS, web development, and cybersecurity — 2026-W27
tags: beginners, devjournal, webdev, swift
series:
canonical_url:
cover_image: https://raw.githubusercontent.com/Umitomo-lab/devto-articles/main/articles/published/202612_WeekDevLog-2026-W27/weekly_dev_cover_image.png
---

<!--
【MEMO】
■ タグの選択
tagsは最大4つまでなので、以下の中から必要なタグを選択する。,区切りで記述する。
beginners, devjournal, webdev, swift , security
-->

## 🗓️ This Week

- Santa visited our family again this year! 🎅 My kids had put a lot of effort into writing their letters to Santa, and it was wonderful to see their excitement when they found their presents.

- Work has been getting busier lately, leaving me with less time to work on my personal projects. Still, moments like these remind me how much I owe to the **support of the people around me** 🙂.

- On the development side, I continued working on the **game-style note quiz** for my iOS music practice app, **ToneDrill**🎸. I spent much of my time stepping through automated tests in Xcode to understand the quiz's calculation logic, one function at a time.

- I also used an **online Swift compiler** to try out standard library functions while reading Apple's official documentation. It was really convenient to write small examples and check their results without opening Xcode.

---

## 📱 iOS (SwiftUI)

### Reviewing the quiz calculation logic 🔍

- Stepped through Swift Testing tests in Xcode and inspected intermediate values using LLDB commands such as `po`.
- Reviewed how the quiz selects four unique note names and avoids repeating the previous question.
- Checked how the score and accuracy are calculated.
- Traced how **Hard mode** tracks used fret positions and resets them for each note when all valid positions have been used.

### Learning Swift through small experiments 💻

- Reviewed Swift collection APIs, including `reduce(into:_:)`, `prefix(_:)`, `dropFirst()`, `Dictionary`, and `Set`, using Apple's official documentation.
- Used an online Swift compiler to run small examples, change input values, and check the results of individual functions, including score calculations and collection operations.

### Continuing implementation 🛠️

- Implemented the core state and timing logic for the timed quiz, including answer feedback, pausing, and recovery from interruptions.
- Added automated tests for timing and state transitions, and documented the remaining checks for the next Xcode review.

**My progress this week:** I made progress on the quiz implementation while developing a better understanding of the Swift functions used in its calculation logic. 🚀

---

# 💡 Key Takeaways

## 🧩 Swift Learning

### `reduce(into:_:)`

- Passes a mutable accumulator (`inout`) and each element to a closure, allowing the accumulator to be updated directly.
- This can be used to remove duplicate elements while preserving the order in which they first appear.

```swift
let notes = ["C", "C", "D", "E"]

let uniqueNotes = notes.reduce(into: [String]()) { result, note in
    if !result.contains(note) {
        result.append(note)
    }
}

print(uniqueNotes) // ["C", "D", "E"]
```

**Reference:** [reduce(into:\_:)](https://developer.apple.com/documentation/swift/array/reduce%28into%3A_%3A%29)

### `ArraySlice` and Collection Indices

- `prefix(_:)` returns a subsequence containing up to the specified number of elements. For an array, the returned type is `ArraySlice`.
- `Array(...)` converts an `ArraySlice` into an array with zero-based indices, avoiding the need to retain the original array's entire storage through a long-lived slice.
- `dropFirst()` preserves the original collection's indices. An index returned by `firstIndex(where:)` (the first matching index, or `nil`) can therefore be passed directly to `swapAt(_:_:)` on the original array.

```swift
let candidates = ["C", "D", "E", "F", "G"]
var notes = Array(candidates.prefix(4))

let remaining = notes.dropFirst()

print(remaining.startIndex) // 1

if let index = remaining.firstIndex(where: { $0 == "D" }) {
    notes.swapAt(0, index)
}

print(notes) // ["D", "C", "E", "F"]
```

In my quiz, the group contains exactly four distinct note names; fewer than four unique candidates cause the group generation to return `nil`.

**References:** [prefix(\_:)](https://developer.apple.com/documentation/swift/collection/prefix%28_%3A%29) · [ArraySlice](https://developer.apple.com/documentation/swift/arrayslice) · [dropFirst(\_:)](https://developer.apple.com/documentation/swift/collection/dropfirst%28_%3A%29) · [firstIndex(where:)](https://developer.apple.com/documentation/swift/collection/firstindex%28where%3A%29) · [swapAt(_:_:)](https://developer.apple.com/documentation/swift/array/swapat%28_%3A_%3A%29)

### `max(_:_:)` and `rounded()`

- `max(_:_:)` returns the larger of two values. It can be used to prevent a score from becoming negative.
- `rounded()` rounds a floating-point value to the nearest integral value by default, with halfway cases rounded away from zero.
- `Int(...)` converts the rounded floating-point value to an integer.

```swift
print(max(0, -25))             // 0
print((88.89).rounded())      // 89.0
print(Int((88.89).rounded())) // 89
```

In the quiz's accuracy calculation, the counts are converted to `Double` before division, and zero answered questions are handled before calculating the percentage.

**References:** [max(_:_:)](https://developer.apple.com/documentation/swift/max%28_%3A_%3A%29) · [rounded(\_:)](https://developer.apple.com/documentation/swift/floatingpoint/rounded%28_%3A%29) · [FloatingPointRoundingRule.toNearestOrAwayFromZero](https://developer.apple.com/documentation/swift/floatingpointroundingrule/tonearestorawayfromzero)

### `Dictionary` and `Set`

- A dictionary's default subscript provides a default value when a key does not exist. Mutating a value-type collection through this subscript writes the updated value back into the dictionary.
- `Set.insert(_:)` inserts an element only if an equal element is not already present. Elements in a `Set` must conform to `Hashable`.

```swift
var positions: [String: Set<Int>] = [:]

positions["C", default: []].insert(3)
positions["C", default: []].insert(3)
positions["D", default: []].insert(5)

print(positions["C"] ?? []) // [3]
print(positions["D"] ?? []) // [5]
```

In my app, I use a `Set<FretPosition>` for each note name. The `FretPosition` type conforms to `Hashable`, with synthesized equality and hashing based on its stored properties.

**References:** [Dictionary default subscript](https://developer.apple.com/documentation/swift/dictionary/subscript%28_%3Adefault%3A%29) · [Set.insert(\_:)](https://developer.apple.com/documentation/swift/set/insert%28_%3A%29-nads) · [Hashable](https://developer.apple.com/documentation/swift/hashable)

### Filtering and Checking Collections

- `filter(_:)` returns elements that satisfy a specified condition, while `contains(_:)` checks whether a collection contains a particular element.
- `guard !collection.isEmpty` allows execution to continue only when the collection is not empty.
- `isSubset(of:)` checks whether every element of one set is contained in another set.
- `removeValue(forKey:)` removes a specified key and its associated value from a dictionary.

```swift
let correctPositions = [1, 3, 5]
let usedPositions: Set<Int> = [1, 3]

let unusedPositions = correctPositions.filter {
    !usedPositions.contains($0)
}

print(unusedPositions) // [5]

print(Set(correctPositions).isSubset(of: usedPositions))
// false
```

I used these features to identify unused fret positions and reset the history for a note once all its valid positions had been used.

**References:** [Set.isSubset(of:)](https://developer.apple.com/documentation/swift/set/issubset%28of%3A%29-1d7pp) · [Dictionary.removeValue(forKey:)](https://developer.apple.com/documentation/swift/dictionary/removevalue%28forkey%3A%29) · [Swift — Control Flow](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/controlflow/)

## 💻 Learning Swift with an Online Compiler

This week, I found online Swift compilers particularly useful for learning Swift standard library functions.

While reading the official documentation, I could write and run small code examples, try different inputs, and immediately check the results without opening Xcode.

**My takeaway:** Online Swift compilers are convenient tools for experimenting with Swift functions and understanding how they work.

---

# 🚀 Next Week

- Review the quiz's **run controller and automated tests** in Xcode, focusing on Observation, injected closures, asynchronous tasks, deadline-based timing, and the question flow.
- Organize the UI adjustments for my portfolio site in Notion, then continue making small refinements.
- Continue working on the **AI Security Learning Path**.

---

# 🌈 Goals for This Year

## 📱 iOS (SwiftUI)

- Build a solid foundation in SwiftUI and create at least one iOS app.

## 🌐 Web Development

- Continue posting learning logs on Dev.to and eventually turn them into a portfolio site using React Router v7.

## 🔐 Security (TryHackMe)

- Continue learning cybersecurity on TryHackMe.
