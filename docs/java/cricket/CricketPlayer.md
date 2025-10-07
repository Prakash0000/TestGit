# CricketPlayer

- **Package**: `cricket`
- **Visibility**: `public class`

## Overview
`CricketPlayer` models a cricket player with innings, total runs, and not-out counts. It can compute a batting average and print details. It also includes simple array utilities.

## Constructors
- `CricketPlayer()`
  - Creates a new player with zeroed stats and empty name.

## Fields
- `private int noInnings`
- `private int totalRun`
- `private int noNotOut`
- `private float batAvg`
- `private String cName`

## Methods
- `public void setData(String cName, int noInnings, int totalRun, int noNotOut)`
  - Sets the player's name and stats. Resets `batAvg` to 0.
  - Throws: none

- `public static float findAvg(int noInnings, int totalRun)`
  - Returns batting average as `totalRun / noInnings`.
  - Note: integer division is used before casting to float; consider `(float) totalRun / noInnings` to avoid truncation and handle division-by-zero.

- `public static void sort(CricketPlayer[] players, int n)`
  - Swaps elements in a nested loop; current implementation does not compare and effectively reverses segments. Intended as a placeholder for sorting.

- `public void disp()`
  - Prints the player details and computed average to standard output.

## Usage Examples
### Create and display a player
```java
CricketPlayer player = new CricketPlayer();
player.setData("Sachin", 300, 15921, 33);
player.disp();
```

### Compute average directly
```java
float avg = CricketPlayer.findAvg(10, 450); // returns 45 (integer division)
```

### Sort an array of players (placeholder)
```java
CricketPlayer[] players = new CricketPlayer[] {p1, p2, p3};
CricketPlayer.sort(players, players.length);
```

## CLI Example (from `main`)
Reads multiple players from `Scanner`, stores them, "sorts", and prints details.

```java
// Compile
// javac -d out cricket/src/cricket/CricketPlayer.java

// Run
// java -cp out cricket.CricketPlayer
```

## Notes
- Consider validating inputs (e.g., `noInnings > 0`).
- Consider implementing a real comparator-based sort (by average or runs).
- `batAvg` field is unused except being set to 0; you can remove or compute lazily.
