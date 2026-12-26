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

---

## 📱 iOS (SwiftUI)

- Reviewed the Note Quiz calculation layer by stepping through its Swift Testing tests and inspecting values with LLDB commands such as `po`.
- Traced how the mini-bag removes duplicate note names, selects up to four candidates, and avoids repeating the previous note at the beginning.
- Confirmed the behavior of the relevant Swift collection APIs against Apple’s official documentation.
- Continued the Note Quiz Phase 1 review through the Answered, Score, and Accuracy calculation tests.
- Examined `max(_:_:)` and `rounded()` using Apple’s Swift documentation.
- Traced how Dictionary default subscripting and `Set.insert(_:)` record unique fret positions by note name.
- Continued the Task 9-E Phase 1 review through the test that resets one note’s used positions after every valid fret position has been used.
- Traced the Hard-mode position cycle through `Set`, `filter`, `contains`, `guard`, `isSubset(of:)`, and `Dictionary.removeValue(forKey:)`.
- Used browser-based Swift environments to run small examples and understand how several automated test cases evaluate different inputs.
- Implemented the core state and timing logic for a timed quiz, including answer feedback, pauses, background interruptions, and safe recovery.
- Added automated tests for key timing and state-transition scenarios, then documented the remaining checks for the next Xcode review.

---

# 💡 Key Takeaways

- `reduce(into:)` passes a mutable accumulator into the closure for each element, making it suitable for building arrays or dictionaries without repeatedly creating new accumulator values.
- `prefix(_:)` returns a subsequence—an `ArraySlice` for an array—so wrapping it in `Array(...)` creates an independent `[Element]`; this is useful for a returned result and prevents a small slice from retaining the original array’s entire storage.
- `dropFirst()` preserves the original collection’s indices, allowing `firstIndex(where:)` to find a replacement index that can be passed directly to `swapAt(_:_:)`.
- `max(0, calculatedScore)` enforces a zero minimum without additional conditional logic.
- `rounded()` uses standard nearest-value rounding by default and still returns a floating-point value, so `Int(...)` performs the final type conversion.
- A Dictionary’s default subscript can create and write back a missing value during mutation, while `Set.insert(_:)` prevents duplicate positions.
- `Set.insert(_:)` prevents duplicate `FretPosition` values because `FretPosition` conforms to `Hashable`, while the dictionary keeps each note name’s position set separate.
- A `guard` statement continues only when its condition is `true`; `!correctPositions.isEmpty` reverses `isEmpty` so an empty collection produces `false`, enters `else`, and returns early.
- `isSubset(of:)` detects when all correct positions have been used, and `removeValue(forKey:)` then removes only that note’s complete dictionary entry to begin a new position cycle.
- Browser-based Swift compilers are useful for isolating pure functions and interactively understanding parameterized test cases without opening Xcode.
- A site’s Swift version and Linux target help explain which language features are available, but they do not guarantee support for Apple frameworks or Swift Testing.
- Deadline-based timers and separate handling for `inactive` and `background` states make paused quiz timing more accurate and predictable.

---

# 🚀 Next Week

- Notionの内容を基に記載してください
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
