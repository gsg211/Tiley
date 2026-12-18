# Architecture

## Class Diagram

```mermaid
classDiagram
    class ITile {
        <<interface>>
        +getId() string
        +getTexture() string
    }

    class DebugTile {
        +id: string
        +texture: string
    }

    class ConstraintTile {
        +id: string
        +texture: string
        +adjacency: Map~string, float~
        +allows(neighborId: string) bool
        +weight(neighborId: string) float
    }

    class Cell {
        +domain: Set~ITile~
        +remove(tile: ITile) bool
        +collapse(tile: ITile)
        +isCollapsed() bool
        +isEmpty() bool
        +getTile() ITile
        +saveState()
        +restoreState()
    }

    class GameMap {
        +width: int
        +height: int
        +cells: Cell[][]
        +get(x, y) Cell
        +neighbors(x, y) Cell[]
    }

    class IGenerator {
        <<interface>>
        +generate() bool
    }

    class DebugGenerator {
        -map: GameMap
        -tiles: DebugTile[]
        +addTile(tile: DebugTile)
        +generate() bool
    }

    class ForwardCheckingGenerator {
        -map: GameMap
        -tiles: ConstraintTile[]
        +generate() bool
        +addTile(tile: ConstraintTile)
        -initDomains()
        -solve() bool
        -pickCell() Cell
        -orderValues(cell: Cell) ITile[]
        -computeWeight(cell: Cell, candidate: ConstraintTile) float
        -assign(cell: Cell, tile: ConstraintTile) bool
        -undo(cell: Cell)
    }

    class Renderer {
        -map: GameMap
        +draw()
    }

    ITile <|.. DebugTile
    ITile <|.. ConstraintTile
    IGenerator <|.. DebugGenerator
    IGenerator <|.. ForwardCheckingGenerator
    GameMap *-- Cell
    Cell o-- ITile
    DebugGenerator --> GameMap
    DebugGenerator --> DebugTile
    ForwardCheckingGenerator --> GameMap
    ForwardCheckingGenerator --> ConstraintTile
    Renderer --> GameMap
    Renderer ..> ITile
```

There are 2 types of tiles: Constraint tiles used in the forward checking algorithm and Debug tiles used to test the map rendering

