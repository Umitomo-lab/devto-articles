---
title: Weekly Dev Log 2026-W26
published: false
description: Weekly learning log of iOS, web development, and cybersecurity — 2026-W26
tags: beginners, devjournal, webdev, swift
series:
canonical_url:
cover_image: https://raw.githubusercontent.com/Umitomo-lab/devto-articles/main/articles/published/202612_WeekDevLog-2026-W26/weekly_dev_cover_image.png
---

<!--
【MEMO】
■ タグの選択
tagsは最大4つまでなので、以下の中から必要なタグを選択する。,区切りで記述する。
beginners, devjournal, webdev, swift , security
-->

## 🗓️ This Week

- A lot has been happening at work lately, and there were several days when I couldn't make progress on my app or update my Dev.to log. As my role has changed and I've taken on more responsibility, I've started looking at familiar situations from a different perspective. **Making decisions isn't always as straightforward as it used to be**, and I sometimes find myself overthinking things.

- Then I came across a quote on social media: **“Done is better than perfect.”** It reminded me that I don't have to make every decision perfectly before moving forward. I still have a lot of new challenges ahead, but that simple message helped me approach them with a more positive mindset 🙂.

- On the development side, I continued designing a **game-style note quiz** for my iOS music practice app, **ToneDrill**🎸. This time, I focused on finalizing the **Playing and Result screens** and turning the gameplay rules into clear implementation decisions.

- I worked with **Codex and Figma** to compare UI ideas, review animated transitions, and define how the game should behave when it starts, finishes, or gets interrupted. I learned that seeing a screen in motion can reveal issues that are easy to miss in a static mockup 🎮.

---

## 📱 iOS (SwiftUI)

### Finalizing the gameplay screens 🎮

- Reviewed multiple UI proposals for the **Playing screen** and approved a design to use as the implementation baseline.
- Finalized the **Result screen** for both a normal finish and a **new best score**, combining the strongest parts of different proposals.
- Worked with Codex to clarify how answer feedback, score display, and best-score storage should behave.
- Recorded the approved decisions and remaining implementation steps in the project documentation.

### Testing interactions with Figma motion prototypes 🎨

- Created motion prototypes for two UI directions and compared their behavior, not just their appearance.
- Reviewed the **Start countdown**, **Time Up**, and **Resume after interruption** sequences.
- Adjusted the Start sequence so the gameplay screen is visible but **temporarily locked** until the countdown finishes.
- Clarified that **Resume** applies when an interrupted game returns to the foreground—not when starting a new game.
- Compared **Standard Motion** with **Reduce Motion** behavior so the interactions remain understandable when reduced animation is preferred.

### Preparing for implementation 🛠️

- Reviewed the implementation notes with Codex using a short guide to the sections that required my decisions.
- Confirmed the intended behavior for feedback, interruption recovery, best-score persistence, and a staged implementation plan.
- Updated the documentation and saved the approved design state before moving into implementation.

**My progress this week:** The quiz's visual design and interaction rules are much clearer now. I can move on to implementation with fewer unanswered questions! 🚀

---

# 💡 Key Takeaways

## 🎨 Using Codex and Figma to Review UI Behavior

### A static design doesn't show the whole interaction

Previously, I mainly compared screenshots and written UI descriptions. This week, I used **motion prototypes in Figma** to review how the quiz changes between states.

For example, the Start sequence needs to show the Playing screen while preventing interaction until the countdown ends. The Resume sequence is different: it belongs to a game that was already running before the app was interrupted.

Seeing those sequences in motion helped me identify the difference more clearly than a static screen could.

**My takeaway:** When a UI depends on timing, transitions, or temporarily disabled controls, I should review **how it behaves**, not only how it looks.

### Accessibility behavior should be reviewed too

I also compared the regular animated transitions with **Reduce Motion** alternatives. This made it easier to check whether the same state changes and feedback would still be understandable with less animation.

**My takeaway:** Motion is part of a UI specification. I need to define both the intended transition and how the interface communicates the same information when animation is reduced.

## 🧩 Turning Design Proposals into Clear Decisions

### Separate the game states before implementation

Reviewing the prototypes helped me distinguish several behaviors that could otherwise be confused:

- **Start:** Show the pre-playing screen and prevent input until the countdown is complete.
- **Playing:** Accept answers and display feedback according to the game rules.
- **Time Up:** End the timed run and proceed to the appropriate result state.
- **Resume:** Recover an already-started game after an interruption, rather than treating it as a new start.
- **Result:** Display the final outcome, including a distinct indication when a new best score has been achieved.

This gave me a clearer basis for discussing the implementation with Codex.

**My takeaway:** Even when two screens look similar, they may represent different **game states** with different rules. Defining those rules explicitly before coding makes the design easier to review and test.

### Ask for a focused review instead of rereading everything

The implementation document became quite long as we refined the designs. Reading it from beginning to end each time was difficult, so I asked Codex for a **concise overview of the decisions I needed to make**.

That helped me concentrate on unresolved questions, confirm the intended behavior, and approve the next steps without losing track of the overall plan.

**My takeaway:** AI-generated documentation is most useful when I can review it critically. A **decision-focused summary** makes that review much more manageable.

### A useful workflow still has a cost

Connecting Codex with Figma made it much easier to review and refine the UI visually. However, creating and iterating on the designs and animations also used **considerably more ChatGPT usage credits** than my usual development work.

**My takeaway:** I want to keep using visual prototypes where they add real value, especially for complex state transitions, rather than creating them for every small UI change.

---

# 🚀 Next Week

- Review the quiz's **Swift game logic and automated tests** using Xcode and LLDB, focusing on question selection, score calculations, unique fret positions, and the collection APIs behind them—including `reduce(into:)`, `prefix(_:)`, `ArraySlice`, `Set`, and `Dictionary`.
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
