# TCG Practice Client - Unity/C# Rules Engine Case Study

This is a public-safe case study for a private Unity project. It describes the engineering approach without publishing source code, copyrighted assets, complete card data, or a playable build.

## Overview

I am building a personal PC practice client for a modern trading card game. The goal is to make a local tool where I can test decks, practice rules interactions, and play against bots.

The project is currently focused on rules correctness and fast iteration rather than final UI polish.

## Goals

- Enforce legal plays instead of relying on manual tracking
- Explain why actions are illegal
- Show card effect steps clearly
- Support chain, priority, reactions, and targeting
- Let a solo player test against a basic bot
- Keep printed card data separate from effect implementation
- Add cards in small vertical slices with tests

## Current System Shape

```mermaid
flowchart TD
    UI["Unity IMGUI Prototype UI"] --> Actions["Legal Action Generator"]
    Actions --> Rules["Rules Engine"]
    Bot["Bot Driver"] --> Actions
    Rules --> State["Game State"]
    State --> Zones["Deck / Hand / Base / Battlefield / Discard / Hidden"]
    State --> Chain["Chain and Priority"]
    Rules --> Effects["Card Effect Implementations"]
    Data["Card Definitions"] --> Effects
    Tests["Unity EditMode Tests"] --> Rules
```

## Implemented Areas

- Player and card instance model
- Deck, hand, base, battlefield, discard, hidden, and chain zones
- Turn flow, draw, end turn, and active-player switching
- Rune cost checks and ready/exhausted resource tracking
- Legal action generation with failure reasons
- Target selection for unit, spell, battlefield, and discard interactions
- Chain and priority windows
- Reaction-style cards
- Predict-style top-deck choice flow
- Hidden cards
- Basic battlefield movement and showdown resolution
- Temporary Might modifiers
- Attached gear representation
- Bot action selection for automated solo testing
- Prototype board UI with card image inspection

## Testing

The project uses Unity EditMode tests for rules behavior. The current local suite has covered hundreds of regression checks across action validation, chain resolution, movement, targeting, card effects, and card-data implementation coverage.

Recent local verification reached:

- 390 passing EditMode tests
- Clean C# compile for the Unity editor assembly

## Why The Source Is Private

This project is a personal-use practice tool. It intentionally stays private because it may reference third-party card-game concepts, names, and images while in development. The public version is limited to architecture, process, and engineering notes.

## What This Demonstrates

- Translating a complex rules system into maintainable C# code
- Building gameplay logic that can be tested outside of Play Mode
- Separating card metadata from implemented behavior
- Handling regression-heavy work without breaking older interactions
- Using small vertical slices instead of attempting a full card pool at once
- Designing UI around rule testing before visual polish

## Next Milestones

- Finish a smaller playable card pool before broad expansion
- Add deckbuilding constraints around legends, champions, domains, and rune choices
- Improve rune UI for ready/exhausted state
- Improve bot heuristics and eventually add difficulty levels
- Expand card effect coverage by shared templates
- Continue replacing placeholder UI with a clearer playfield layout
