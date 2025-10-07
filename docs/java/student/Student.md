# Student (root project)

- **Package**: `student`
- **Visibility**: `public class`

## Overview
This `Student` variant stores a roll number (auto-incremented), name, and percentage, provides display and array sorting utilities, and an interactive `main` for input/output.

## Constructors
- `Student()`
  - Initializes fields to defaults and resets the static counter `r` to 0.

## Fields
- `private static int r`
- `private int rollno`
- `private String name`
- `private float per`

## Methods
- `public void setData(String name, float prec)`
  - Assigns an auto-incremented `rollno`, sets name and percentage.

- `public void disp()`
  - Prints the student details.

- `public static void sort(Student[] array, int n)`
  - Performs nested-loop swaps without comparison; effectively reverses segments. Intended as placeholder for sorting.

## Usage Examples
### Create students and display
```java
Student s = new Student();
s.setData("Priya", 88.4f);
s.disp();
```

### Sort an array (placeholder)
```java
Student[] arr = new Student[] {s1, s2, s3};
Student.sort(arr, arr.length);
```

## CLI Example (from `main`)
Reads N students, sets data, "sorts", and prints.

```java
// Compile
// javac -d out StudentClass/src/student/Student.java

// Run
// java -cp out student.Student
```

## Notes
- Resetting `r` in the default constructor means the first created object gets roll no 0 for each run; acceptable for small demos.
- The sorting method does not compare; consider implementing comparator-based sort by percentage or name.
