# Student (StudentClass project)

- **Package**: `student`
- **Visibility**: `public class`

## Overview
`Student` stores roll number, name, and percentage. It supports simple object counting, display, and an example `main` that constructs and lists students.

## Constructors
- `Student(int rollno, String name, float per)`
  - Initializes a student with the given attributes.

## Fields
- `private int rollno`
- `private String name`
- `private float per`
- `static int cnt`

## Methods
- `public void disp()`
  - Prints details of the student.

- `public void countObject()`
  - Prints current object count and increments `cnt`.

## Usage Examples
### Create and print a student
```java
Student s = new Student(1, "Riya", 92.5f);
s.disp();
```

### Count objects
```java
Student s1 = new Student(1, "A", 80);
s1.countObject(); // prints Object Count:0
Student s2 = new Student(2, "B", 85);
s2.countObject(); // prints Object Count:1
```

## CLI Example (from `main`)
Creates an array of five students and prints each one.

```java
// Compile
// javac -d out StudentClass/src/student/Student.java

// Run
// java -cp out student.Student
```

## Notes
- `cnt` is only incremented when `countObject()` is called; it does not reflect total instances unless invoked per instance.
- Consider using a static factory or incrementing in the constructor to automatically track instance count.
