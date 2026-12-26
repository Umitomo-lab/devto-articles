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

- On the development side, I continued working on the **game-style note quiz** for my iOS music practice app, **ToneDrill**🎸. Rather than rushing into the next feature, I spent much of my time stepping through automated tests in Xcode and understanding how the implemented logic works, one piece at a time.

- I also used an **online Swift compiler** to run small code examples and explore how different inputs affect the results. Breaking down the implementation into smaller pieces made the code much easier to understand.

---

## 📱 iOS (SwiftUI)

### Reviewing the quiz calculation logic 🔍

- Stepped through Swift Testing tests in Xcode and used LLDB commands such as `po` to inspect values during execution.
- Reviewed how the quiz creates groups of four unique note names and avoids repeating the previous question at the beginning of a new group.
- Checked how the number of answered questions, the score, and the accuracy percentage are calculated.
- Traced how **Hard mode** tracks previously used fret positions for each note and resets them once all valid positions for that note have been used.
- Revisited the relevant Swift APIs using Apple's official documentation.

### Running small Swift examples in the browser 💻

- Used browser-based Swift environments to isolate individual parts of the calculation logic and run them with different inputs.
- Explored the input values and expected results used in parameterized tests, especially for score and accuracy calculations.

### Implementing the timed quiz logic ⏱️

- Implemented the core game state and timing logic, including answer feedback, pausing, and recovery from app interruptions.
- Added automated tests for important timing and state-transition scenarios, and documented the remaining checks for my next Xcode review.

**My progress this week:** I've made progress on both implementation and understanding the code behind the quiz. I'm gradually getting more comfortable reviewing the logic instead of just checking whether the tests pass! 🚀

---

# 💡 Key Takeaways

## 🧩 Swift Learning

### Building a collection with `reduce(into:_:)`

The quiz creates a small group (a _mini-bag_) of four distinct note names from an already shuffled list. To remove duplicates while preserving the order of their first occurrence, it uses `reduce(into:_:)`.

```swift
let notes = ["C", "C", "D", "E", "F", "G"]

let uniqueNotes = notes.reduce(into: [String]()) { result, note in
    if !result.contains(note) {
        result.append(note)
    }
}

print(uniqueNotes) // ["C", "D", "E", "F", "G"]
```

- `reduce(into:_:)` initializes an accumulator with the supplied initial value and passes it to the closure as an `inout` parameter along with each element.
- The closure modifies that accumulator directly. This is particularly useful for building copy-on-write collections such as arrays and dictionaries.
- `contains(_:)` checks whether the note is already in the array, so only its first occurrence is appended.

### Understanding `ArraySlice` and collection indices

Once the quiz has at least four unique notes, it takes the first four using `prefix(_:)`. If the first note is the same as the previous question, it swaps that note with a different one.

```swift
var bag = Array(uniqueNotes.prefix(4))
let previousNote = "C"

if bag.first == previousNote,
   let index = bag.dropFirst().firstIndex(where: {
       $0 != previousNote
   }) {
    bag.swapAt(bag.startIndex, index)
}

print(bag) // ["D", "C", "E", "F"]
```

- `prefix(_:)` returns a subsequence containing at most the specified number of initial elements. For an array, that subsequence is an `ArraySlice`, not an `Array`. The quiz checks that at least four distinct notes exist first; otherwise, it returns `nil`.
- `Array(slice)` creates a separate array value with zero-based indices. This avoids keeping a long-lived slice that may retain the entire original array's storage.
- `dropFirst()` returns a subsequence without the first element while preserving the remaining elements' original indices.
- `firstIndex(where:)` returns the index of the first element satisfying the predicate, or `nil` if no element matches.
- `swapAt(_:_:)` exchanges the elements at two valid indices of a mutable collection.

Here, the first element of `bag.dropFirst()` is at index `1`, not `0`. That is why the index returned by `firstIndex(where:)` can be passed directly to `bag.swapAt(_:_:)` without adding an offset.

**References:** [reduce(into:\_:)](https://developer.apple.com/documentation/swift/array/reduce%28into%3A_%3A%29) · [prefix(\_:)](https://developer.apple.com/documentation/swift/collection/prefix%28_%3A%29) · [ArraySlice](https://developer.apple.com/documentation/swift/arrayslice) · [dropFirst(\_:)](https://developer.apple.com/documentation/swift/collection/dropfirst%28_%3A%29) · [firstIndex(where:)](https://developer.apple.com/documentation/swift/collection/firstindex%28where%3A%29) · [swapAt(_:_:)](https://developer.apple.com/documentation/swift/array/swapat%28_%3A_%3A%29)

### Calculating scores with `max(_:_:)` and `rounded()`

The quiz calculates the score and accuracy from the number of correct and incorrect answers.

```swift
let correct = 16
let wrong = 2
let answered = correct + wrong

let score = max(0, correct * 100 - wrong * 25)
let accuracy = answered > 0
    ? Int((Double(correct) / Double(answered) * 100).rounded())
    : 0

print(score)    // 1550
print(accuracy) // 89
```

- `max(_:_:)` returns the larger of two comparable values. Using `max(0, calculatedScore)` prevents the score from becoming negative.
- Converting the counts to `Double` before division preserves the fractional part of the accuracy calculation.
- `rounded()` uses `.toNearestOrAwayFromZero` by default. It rounds to the nearest integral value, with halfway cases rounded away from zero. The result is still a floating-point value.
- `Int(...)` converts that rounded value to an integer. A check for zero answered questions also prevents division by zero.

For example, 16 correct answers out of 18 gives approximately 88.89%, which becomes 89% after rounding.

**References:** [max(_:_:)](https://developer.apple.com/documentation/swift/max%28_%3A_%3A%29) · [rounded(\_:)](https://developer.apple.com/documentation/swift/floatingpoint/rounded%28_%3A%29) · [FloatingPointRoundingRule.toNearestOrAwayFromZero](https://developer.apple.com/documentation/swift/floatingpointroundingrule/tonearestorawayfromzero)

### Combining `Dictionary` and `Set` to track unique positions

In Hard mode, the quiz records correct fret positions separately for each note name. The following is a simplified example using a string to represent each position.

```swift
var usedPositions: [String: Set<String>] = [:]

usedPositions["C", default: []].insert("5-3")
usedPositions["C", default: []].insert("5-3")
usedPositions["D", default: []].insert("5-5")

print(usedPositions["C"] ?? []) // ["5-3"]
```

- A dictionary's `[key, default: value]` subscript provides a default value when the key is missing. Mutating the returned value-type collection through the subscript writes the updated value back into the dictionary.
- `Set.insert(_:)` adds an element only if an equal element is not already present. A set's elements must conform to `Hashable`.
- In my app, the actual element type is `FretPosition`, which conforms to `Hashable`. Its synthesized equality and hashing use its stored properties: the string number, fret number, and note name.

This allows each note to maintain its own set of used positions without recording the same position twice.

### Filtering unused positions and resetting the cycle

To find the remaining valid answers, the quiz uses `filter(_:)` with `!usedPositions.contains(position)`. This keeps only positions that have not yet been used.

When preparing the next question for the same note, the quiz checks whether all its currently valid positions are already recorded. The following simplified example shows the reset logic using an in-place update. The actual calculator returns an updated value instead.

```swift
func resetIfNeeded(
    for note: String,
    correctPositions: [String],
    usedPositions: inout [String: Set<String>]
) {
    guard !correctPositions.isEmpty else { return }

    let correctSet = Set(correctPositions)
    let used = usedPositions[note, default: []]

    guard correctSet.isSubset(of: used) else { return }

    usedPositions.removeValue(forKey: note)
}
```

- `filter(_:)` produces the elements that satisfy a Boolean predicate. For a `Set`, `contains(_:)` checks whether a given element is present.
- `guard` allows execution to continue past the statement only when its condition is true. Since `!` negates the Boolean value, `!correctPositions.isEmpty` is false for an empty array and triggers the early return.
- `Set(correctPositions)` converts the valid positions into a set.
- `isSubset(of:)` checks whether every element of the first set exists in the second set. The second set may contain additional elements.
- `removeValue(forKey:)` removes both the specified dictionary key and its associated value, leaving other entries intact.

If only some positions have been used, the existing history is preserved. Once every valid position has been used, the quiz clears only that note's history when preparing its next question.

**References:** [Dictionary default subscript](https://developer.apple.com/documentation/swift/dictionary/subscript%28_%3Adefault%3A%29) · [Set.insert(\_:)](https://developer.apple.com/documentation/swift/set/insert%28_%3A%29-nads) · [Hashable](https://developer.apple.com/documentation/swift/hashable) · [Set.isSubset(of:)](https://developer.apple.com/documentation/swift/set/issubset%28of%3A%29-1d7pp) · [Dictionary.removeValue(forKey:)](https://developer.apple.com/documentation/swift/dictionary/removevalue%28forkey%3A%29) · [Swift — Control Flow](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/controlflow/)

## 🧪 Understanding Code Through Tests and Small Experiments

### A passing test is not the same as understanding the code

By stepping through individual tests with Xcode and inspecting values with LLDB, I could see how each function processed its inputs and why the results matched the expected values.

I also ran smaller examples in an online Swift compiler to understand the logic behind **parameterized tests**. Swift Testing can run the same test with different arguments, making it possible to check multiple input and expected-output combinations without writing a separate test for each case.

A browser-based compiler is useful for experimenting with pure Swift logic without opening Xcode. However, its Swift version and compilation target are not enough to guarantee that Apple-specific frameworks or Swift Testing are available. I still need Xcode to review the actual iOS implementation and its tests.

**My takeaway:** Combining automated tests, step-by-step debugging, and small experiments helps me understand not only **whether the code works, but why it works**.

**Reference:** [Implementing parameterized tests — Apple](https://developer.apple.com/documentation/testing/parameterizedtesting)

## ⏱️ Keeping Quiz Timing Consistent

The timed quiz calculates the remaining time from a stored deadline rather than simply subtracting one second on every timer callback. When a refresh is delayed, the displayed time can still be recalculated from the current time and the deadline.

When pausing, the implementation saves the remaining game and feedback durations, then creates new deadlines when resuming. It also distinguishes between a temporary `inactive` state and a transition to the `background`, so an interrupted game can recover according to the situation.

**My takeaway:** Timer callbacks can be delayed, so calculating the remaining duration from a deadline is more reliable than counting callbacks. Separating interruption states also makes the intended recovery behavior clearer and easier to test.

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
