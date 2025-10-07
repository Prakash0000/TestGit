# Project API and Components Documentation

This repository contains simple Java examples organized across small modules. The docs below summarize public classes and their usage, with examples and CLI run instructions.

## Contents
- [Java / cricket / CricketPlayer](java/cricket/CricketPlayer.md)
- [Java / largest / largeAmongThreee](java/largest/largeAmongThreee.md)
- [Java / student / Student (root project)](java/student/Student.md)
- [Java / student / Student (StudentClass project)](java/student/StudentClass.md)

## How to Build and Run Examples
You can compile each class into an output directory and execute via `java` using the fully-qualified class name.

```bash
# CricketPlayer
javac -d out cricket/src/cricket/CricketPlayer.java
java -cp out cricket.CricketPlayer

# largeAmongThreee
javac -d out Largest/src/largest/largeAmongThreee.java
java -cp out largest.largeAmongThreee

# Student (StudentClass project)
javac -d out StudentClass/src/student/Student.java
java -cp out student.Student

# Student (root Student.java) — shares same package
javac -d out Student.java
java -cp out student.Student
```

Notes:
- Ensure the output directory `out` exists or let `javac -d out` create it.
- If both `student.Student` classes are compiled to the same output path, they will conflict. Build/run each example in isolation or use separate output folders.
