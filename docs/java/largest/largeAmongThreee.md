# largeAmongThreee

- **Package**: `largest`
- **Visibility**: `public class`

## Overview
`largeAmongThreee` (note the triple 'e') provides a utility to find the maximum among three integers, along with a simple interactive `main` method.

## Constructors
- `largeAmongThreee()`
  - Initializes an instance; instance fields are set via `setData`.

## Fields
- `private int a, b, c`

## Methods
- `public void setData(int a, int b, int c)`
  - Sets the internal values.

- `public static int max3(int a, int b, int c)`
  - Returns the maximum of the three arguments.

## Usage Examples
### Find max of three numbers
```java
int m = largeAmongThreee.max3(3, 7, 5); // 7
```

### With instances (not required for `max3`)
```java
largeAmongThreee obj = new largeAmongThreee();
obj.setData(3, 7, 5);
int m = largeAmongThreee.max3(3, 7, 5);
```

## CLI Example (from `main`)
Reads triplets and prints the maximum.

```java
// Compile
// javac -d out Largest/src/largest/largeAmongThreee.java

// Run
// java -cp out largest.largeAmongThreee
```

## Notes
- Class name appears misspelled; consider `LargestAmongThree`.
- `setData` is unused by `max3`; consider removing or using in an instance method.
