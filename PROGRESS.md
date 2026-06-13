# Progress Log

This file summarizes public-safe progress on the private Unity/C# TCG practice client.

## Core Gameplay

- Built a basic game-state model for players, card instances, zones, and card definitions
- Added turn flow, draw steps, end turn, active-player switching, and rune refresh
- Added legal action generation and clear illegal-action reasons
- Added target selection flow for cards requiring legal targets
- Added chain and priority flow for spells and reactions
- Added top-deck Predict-style decisions
- Added hidden-card flow
- Added base-to-battlefield movement and initial showdown resolution
- Added temporary Might modification handling

## UI Prototype

- Built an IMGUI playtest board for rapid rules testing
- Added player and opponent zones
- Added card image loading from Unity Resources
- Added card hover/inspection behavior
- Added rules log and card detail panels
- Added visual state for exhausted cards
- Added attached gear display work

## Bot Testing

- Added a simple bot that can take legal actions
- Added automatic bot progression for smoother solo testing
- Future improvement planned: difficulty levels and smarter target selection

## Card Coverage Approach

The project started with small vertical slices:

- Implement one card or effect family
- Encode card metadata
- Implement legal targets
- Implement effect resolution
- Add regression tests
- Verify in the Unity prototype

The current near-term strategy is to focus on a smaller playable card pool first, then expand to more sets later.

## Verification

Recent local verification:

- Unity editor assembly compile: clean
- Unity EditMode tests: 390 passing tests
