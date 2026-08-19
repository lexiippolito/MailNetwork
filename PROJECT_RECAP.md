# MailNetworker: Project Recap

## Project Overview
**MailNetworker** is a mobile game combining graph theory puzzles with cute animation and incremental progression mechanics (inspired by Tiny Tower).

### Core Concept
- Mail network simulator disguised as graph theory puzzles
- Different puzzle types: traveling salesman, shortest path, route creation, etc.
- Coin accumulation system for cosmetics and in-game advantages (better trucks, shortcuts)
- Every user experiences all puzzle types and difficulty modes (no pay-to-win)

## Technical Decisions

### Platform & Engine
- **Target:** Native iOS first (Swift + SwiftUI for UI, SpriteKit for visuals)
- **Future:** Android port after iOS MVP
- **Why Swift:** No engine learning curve, quick iteration, ships to TestFlight easily
- **Engine:** SwiftUI + SpriteKit (proven combo for indie games)

### Visual Style
- Cute 3D boxy/chunky mail trucks
- Mix of pixel art and 3D elements
- Cute characters (to be added post-MVP)
- Simple mailbox nodes

### MVP Scope (1-2 months)
- 2-3 puzzle types (start with shortest path)
- 2-3 difficulty tiers per puzzle
- Basic coin system (earn → spend on cosmetics)
- No characters yet (saves development time)

### Timeline & Philosophy
- MVP-first approach to avoid scope creep and maintain momentum
- Ship early and often to real devices (TestFlight)

## Puzzle Logic: Shortest Path (Starting Point)

### Puzzle Definition
- **Graph:** Nodes (post offices + mailboxes) connected by edges
- **Goal:** Find the shortest path from start node (post office) to end node (another post office)
- **Win Condition:** Player's path distance equals the shortest possible distance
- **Multiple Solutions:** OK if multiple paths tie for shortest—all count as wins

### Core Data Types
```swift
struct Node {
    let id: Int
    let position: CGPoint
    let type: NodeType  // .postOffice or .mailbox
}

enum NodeType {
    case postOffice
    case mailbox
}

struct Edge {
    let from: Int
    let to: Int
    let weight: Double
}

struct ShortestPathPuzzle {
    let nodes: [Node]
    let edges: [Edge]
    let startNodeId: Int
    let endNodeId: Int
    let shortestDistance: Double  // pre-computed
}

struct PlayerSolution {
    let path: [Int]  // sequence of node ids
}
```

### Game Engine Functions
1. **calculatePathDistance()** — Validates path and returns total distance (or nil if invalid)
2. **checkWin()** — Checks if player's path equals shortest distance
3. **computeShortestPath()** — Dijkstra's algorithm to pre-compute shortest distance

### Architecture
- **Separation of concerns:** Game logic (engine) is independent of UI
- Logic is testable without rendering
- UI is a thin layer that sends `PlayerSolution` to engine and displays results

### Next Steps to Decide
- **Player input method:** How do players submit their solution?
  - Tap nodes in sequence?
  - Drag to draw lines?
  - Other interaction model?

## Future Puzzle Types (Brainstorm)
1. **Route Creation / Traveling Salesman:** Visit all mailboxes, optimize for shortest distance or stay under distance limit
2. **Constraint-based puzzles:** Avoid certain nodes, use specific edges, visit in specific order, etc.

## User (Lexapedia)
- First-time using Claude
- First-time building a game
- No prior game engine experience
- Prefers MVP-first, pragmatic approach
- Strong preference for conciseness (minimal explanation/verbosity)
