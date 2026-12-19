# Course Prerequisite Checker

A Java command-line application for analyzing university course dependencies and enrollment eligibility using directed graphs, adjacency lists, breadth-first search (BFS), and recursive graph traversal.

## Project Overview

University course catalogs often contain prerequisites that depend on other prerequisite courses. For example, a student may need to complete an introductory programming course before taking data structures, which may then be required for advanced computer science courses.

The Course Prerequisite Checker models these relationships as a graph and analyzes a student's completed coursework to help answer two practical questions:

- Which courses is the student eligible to take next?
- Which additional prerequisites must the student complete before taking a specific course?

The project demonstrates how fundamental data structures and graph algorithms can be applied to an academic planning problem. It includes a sample dataset containing 23 courses and 29 prerequisite relationships, primarily in computer science and mathematics.

## Features

| Feature | Description | Status |
| --- | --- | --- |
| Adjacency list generation | Converts course and prerequisite data into a graph representation. | Implemented |
| Enrollment eligibility | Identifies courses for which all required prerequisites are satisfied. | Implemented |
| Prerequisite analysis | Traverses direct and indirect dependencies to identify outstanding prerequisites for a target course. | Implemented |
| Prerequisite validation | Intended to determine whether adding a prerequisite relationship would introduce a cycle. | Partial implementation |
| Semester planning | Intended to organize remaining prerequisites into a semester-by-semester plan. | Not yet implemented |

## How It Works

### 1. Modeling courses as a directed graph

Each course is represented as a vertex in a directed graph. An edge connects a course to one of its prerequisites.

For example, a portion of the supplied course dataset contains the following relationships:

```text
cs213
  └── cs112
      ├── cs111
      └── mat151
```

In this example, a student must complete `cs112` before enrolling in `cs213`. Completing `cs112` also implies that its prerequisites, `cs111` and `mat151`, have been satisfied.

The program represents this information using adjacency lists, where every course is associated with a list of its direct prerequisites:

```text
cs111
mat151
cs112 cs111 mat151
cs213 cs112
```

This representation avoids the need for a full adjacency matrix and allows graph algorithms to follow prerequisite relationships. The system treats all listed prerequisites for a course as required; alternative prerequisite combinations and co-requisite rules are not modeled.

### 2. Enrollment eligibility using breadth-first search

The eligibility module reads a list of completed courses and uses breadth-first search (BFS) to identify their direct and indirect prerequisites.

The algorithm uses a queue to explore prerequisite relationships and a HashSet to track courses already visited:

1. Add each reported completed course to the traversal queue.
2. Remove a course from the queue and mark it as completed.
3. Add its unvisited prerequisites to the queue.
4. Repeat until all reachable prerequisites have been explored.
5. Examine the remaining courses in the catalog and identify those whose direct prerequisites are all satisfied.

Using a set prevents the same course from being processed repeatedly and allows the program to check whether prerequisite requirements have been met.

The resulting list excludes courses that have already been completed or inferred as completed.

### 3. Identifying missing prerequisites

The prerequisite analysis module accepts a target course and a list of courses the student has already completed.

It recursively traverses the target course's prerequisite relationships, checking each encountered dependency against the student's completed coursework. The module also expands the prerequisite relationships of previously completed courses. Courses already satisfied are excluded, and duplicate entries are removed from the final output.

For example, if a student has completed only `cs111` and wants to enroll in `cs213`, the expected outstanding prerequisites in the example above are:

- `mat151`
- `cs112`

The target course itself is not included in its own list of prerequisites.

This allows students to identify additional coursework needed before requesting enrollment in more advanced courses.

### 4. Prerequisite validation and cycle detection

A proposed prerequisite relationship should not create a circular dependency. For example, a cycle occurs if Course A requires Course B while Course B also requires Course A.

The repository contains a preliminary depth-first search (DFS) implementation in `ValidPrereq.java` intended to detect circular dependencies. The command-line integration and graph initialization are incomplete, however, so this module should not yet be used to validate prerequisite relationships.

### 5. Semester-by-semester scheduling

The repository also contains a scaffold for `SchedulePlan.java`. Its intended purpose is to determine how many semesters a student needs to complete outstanding prerequisites and group courses into semesters according to their dependencies.

This functionality is planned but is not implemented in the current version.

## Technologies and Concepts

- **Programming language:** Java
- **Programming paradigm:** Object-oriented programming
- **Data structures:** Directed graphs, adjacency lists, ArrayLists, HashMaps, HashSets, queues
- **Algorithms:** Breadth-first search, recursive dependency traversal, and preliminary depth-first search
- **Java libraries:** Java Collections Framework, BufferedReader, FileReader
- **Application interface:** Command-line arguments and file-based input/output

## Project Structure

```text
PreReqChecker/
├── src/
│   └── prereqchecker/
│       ├── AdjList.java         # Reads catalog data and generates adjacency lists
│       ├── AdjacencyList.java   # HashMap-based adjacency list helper
│       ├── Courses.java         # Course model and prerequisite collections
│       ├── Eligible.java        # Enrollment eligibility and BFS traversal
│       ├── NeedToTake.java      # Outstanding prerequisite analysis
│       ├── ValidPrereq.java     # Preliminary prerequisite validation
│       ├── SchedulePlan.java    # Planned semester scheduling
│       ├── StdIn.java           # Input utility
│       └── StdOut.java          # Output utility
├── bin/                         # Compiled Java classes
├── adjlist.in                   # Sample course catalog and dependencies
├── eligible.in                  # Sample completed-course input
├── needtotake.in                # Sample target-course input
├── validprereq.in               # Sample proposed prerequisite input
└── scheduleplan.in             # Sample schedule planning input
```

## Getting Started

### Prerequisites

- A Java Development Kit (JDK) with Java 8 or later.
- A terminal or command prompt.

No external dependency installation or build framework is required.

### Compile the project

Open a terminal in the project root (the directory containing `src` and `adjlist.in`) and compile the source files.

**macOS/Linux or Git Bash:**

```bash
mkdir -p bin
javac -d bin src/prereqchecker/*.java
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force bin | Out-Null
javac -d bin (Get-ChildItem src/prereqchecker/*.java).FullName
```

### Run the application

Each implemented module has its own command-line entry point. The final argument specifies the file to which results are written.

**Generate an adjacency list:**

```bash
java -cp bin prereqchecker.AdjList adjlist.in adjlist.out
```

**Determine eligible courses:**

```bash
java -cp bin prereqchecker.Eligible adjlist.in eligible.in eligible.out
```

**Identify outstanding prerequisites:**

```bash
java -cp bin prereqchecker.NeedToTake adjlist.in needtotake.in needtotake.out
```

Open the corresponding `.out` file to review the results. The output order is not guaranteed to be the same for every module.

## Input File Formats

### Course catalog

The catalog input file contains:

1. The number of courses.
2. One course identifier per line.
3. The number of prerequisite relationships.
4. Each relationship as a course ID followed by its prerequisite ID.

Example (`adjlist.in`):

```text
4
cs111
mat151
cs112
cs213
3
cs112 cs111
cs112 mat151
cs213 cs112
```

This is a reduced example for illustrating the file format. The repository includes a larger sample catalog.

### Eligibility input

The eligibility input file contains the number of completed courses, followed by their identifiers on separate lines.

Example:

```text
2
cs111
mat151
```

For the reduced catalog above, the expected eligible course is:

```text
cs112
```

### Outstanding prerequisite input

The input for the prerequisite analysis module contains the desired course, the number of completed courses, and the completed course identifiers.

Example:

```text
cs213
1
cs111
```

For the reduced catalog, the expected remaining prerequisites are `cs112` and `mat151` (order may vary).

The examples describe the intended results of the algorithms and are not presented as independently executed test results.

## Design Considerations

The project separates the course data model from the command-line tools so that graph construction, eligibility checking, and prerequisite analysis can be handled by separate Java classes.

The implementation assumes that course identifiers are valid, input files follow the specified format, and the supplied prerequisite graph does not contain cycles. It also assumes that completing a course implies completion of all its prerequisites. The eligibility module uses a visited set to avoid repeated graph visits, while the recursive prerequisite analysis requires additional cycle protection and optimization for larger or malformed graphs.

## Future Enhancements

- Complete prerequisite cycle detection and validate proposed edges against the existing graph.
- Implement semester-by-semester planning using topological ordering and dependency levels.
- Add input validation and clearer error messages for invalid course identifiers and malformed files.
- Refactor repeated graph parsing and traversal logic into a shared graph abstraction.
- Improve recursive prerequisite analysis by using visited sets to avoid repeated traversals and duplicate intermediate results.
- Add automated unit and integration tests with JUnit.
- Extend the course model to support elective alternatives, co-requisites, and other enrollment constraints.

## Learning Outcomes

This project demonstrates the application of graph theory and data structures to a real-world dependency analysis problem. It provides hands-on experience in modeling relationships, tracking transitive dependencies, implementing graph traversal algorithms, organizing Java classes, and processing structured data through a command-line interface.
