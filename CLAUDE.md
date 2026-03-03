# CLAUDE.md — CS61B Spring 2025

This file documents the codebase structure, development conventions, and workflow guidance for AI assistants working in this repository.

---

## Repository Overview

This is a personal solutions repository for **UC Berkeley CS61B: Data Structures and Algorithms, Spring 2025**. It contains completed and in-progress assignments across labs, homeworks, and projects.

- **Course site**: https://sp25.datastructur.es/
- **Primary language**: Java (with some Python in lecture examples)
- **Author**: stoicneko

---

## Directory Structure

```
CS61B-sp25/
├── Homeworks/          # Short homework assignments
│   ├── hw0a/           # Java/Python intro
│   ├── hw0b/           # Java/Python intro (part 2)
│   └── hw2/            # Percolation problem
├── Labs/               # Weekly lab exercises
│   ├── lab01/          # Setup
│   ├── lab02/          # Debugging (Part 1)
│   ├── lab03/          # Debugging (Part 2)
│   ├── lab04/          # Git
│   ├── lab05/          # Project 1 Review
│   ├── lab06/          # BSTMap
│   ├── lab07/          # HashMaps
│   ├── lab08/          # Left-Leaning Red-Black Trees (LLRBs)
│   ├── lab09/          # Introduction to Project 3 (tile engine)
│   ├── lab10/          # Tetris
│   └── lab11/          # Comparison-Based Sorts
├── Projects/           # Major programming projects
│   ├── proj0/          # 2048 game (GUI-based)
│   ├── proj0_hardmode/ # Extended 2048 variant
│   ├── proj1a/         # LinkedListDeque61B
│   ├── proj1b/         # ArrayDeque61B + GuitarString
│   ├── proj2a/         # Ngordnet — NGrams (TimeSeries, NGramMap)
│   ├── proj2b/         # Ngordnet — Wordnet (hyponyms)
│   └── proj3/          # BYOW (Build Your Own World — tile-based game)
├── lectureCode-sp25/   # Lecture example code (not assignment solutions)
│   └── library/        # All JAR dependencies (60+ JARs)
├── library-sp25/       # Git submodule — Berkeley shared library
├── README.md           # Progress checklist with links to specs
└── CLAUDE.md           # This file
```

### Standard Assignment Structure

Each assignment (lab, homework, project) follows this layout:

```
<assignment>/
├── src/          # Student-written source code (Java)
├── tests/        # JUnit test files
└── data/         # Optional data files (gitignored for proj2*)
```

---

## Build System

**There is no Maven or Gradle build system.** Java files are compiled and run using the classpath with JARs from `lectureCode-sp25/library/`.

- Do **not** create `pom.xml`, `build.gradle`, or any build config files.
- Dependencies are pre-bundled JARs — do not add new dependency managers.
- The IDE of choice is **IntelliJ IDEA**; `.iml` and `.idea/` files are gitignored.

---

## Testing Framework

**JUnit 5 (Jupiter)** is the primary testing framework.

Key libraries in `lectureCode-sp25/library/`:
- `junit-jupiter-5.9.1.jar` — JUnit 5 core
- `junit-jupiter-api-5.9.1.jar` — annotations and assertions
- `junit-jupiter-engine-5.9.1.jar` — test engine
- `truth-1.1.3.jar` — Google Truth fluent assertions
- `jh61b.jar` — Berkeley CS61B custom grading utilities

### Test Conventions

```java
import org.junit.jupiter.api.*;
import com.google.common.truth.Truth.*;

@Test
@DisplayName("Human-readable test name")
public void testSomething() {
    assertWithMessage("Failure message").that(actual).isEqualTo(expected);
}
```

- Tests live in `tests/` parallel to `src/`
- Test class names are descriptive: `TestMyHashMap`, `TestTask2`, etc.
- Use `@Tag`, `@Order`, and `@Timeout` for advanced test organization
- Prefer Google Truth (`assertWithMessage(...).that(...)`) over raw JUnit assertions

---

## Key Libraries and What They're Used For

| Library | Purpose |
|--------|---------|
| `jh61b.jar` | Berkeley grader utilities, custom test helpers |
| `truth-1.1.3.jar` | Fluent assertions in tests |
| `guava-30.1.1-android.jar` | `@VisibleForTesting`, utility collections |
| `gson-2.10.jar` | JSON serialization (proj2) |
| `spark-core-2.9.4.jar` | Lightweight HTTP server (proj2 browser interface) |
| `xchart-3.8.2.jar` | Plotting/charting (proj2 visualization) |
| `graphics2d-0.33.jar` | 2D graphics for GUI projects |
| `ucb.jar` | UC Berkeley custom utilities |
| `antlr4-runtime-4.11.1.jar` | Parsing support |
| `picocli-4.7.0.jar` | CLI argument parsing |

---

## Project-Specific Notes

### proj0 / proj0_hardmode — 2048
- Packages: `game2048logic`, `game2048rendering`
- Key classes: `GameLogic`, `Model`, `Board`, `Tile`, `Side`
- Student work: `GameLogic.java` (tile movement logic)

### proj1a — LinkedListDeque61B
- Implements the `Deque61B<T>` interface
- Uses a **circular sentinel doubly-linked list** pattern
- No package declaration (default package)
- Both iterative `get()` and recursive `getRecursive()` required

### proj1b — ArrayDeque61B + GuitarString
- Package: `deque`
- Circular array implementation with `nextFirst` / `nextLast` pointers
- Resize: double capacity when full; halve when usage drops below 25% (for arrays ≥ 16)
- `@VisibleForTesting` on `getArrayLen()` for test access
- `GuitarString` in `gh2/` package uses the deque for Karplus-Strong synthesis

### proj2a — Ngordnet (NGrams)
- Packages: `ngrams`, `browser`, `main`, `plotting`, `utils`
- `TimeSeries extends TreeMap<Integer, Double>` — year-to-value mapping
- `NGramMap` — loads word frequency data and total counts; returns `TimeSeries`
- Data files (CSVs, TXTs) are **gitignored** — must be downloaded separately
- `data/` directory has a `.gitkeep` placeholder

### proj2b — Ngordnet (Wordnet)
- Extends proj2a with hyponym graph traversal
- `HyponymsHandler` handles word-net queries
- Uses synsets and hyponyms text files (gitignored)

### proj3 — BYOW (Build Your Own World)
- Packages: `core`, `tileengine`, `utils`
- `TERenderer` — tile engine renderer
- `TETile` / `Tileset` — tile definitions
- `World` — world generation logic (student-implemented)
- `RandomUtils` — seeded randomness utilities

---

## Code Style Conventions

### Java Conventions
- **Naming**: PascalCase for classes, camelCase for methods/variables
- **Generics**: Use `<T>` for single type parameters; longer names for multi-type
- **Packages**: Match directory structure; some early projects use default package
- **Access modifiers**: Fields are often package-private or `public` for testing ease; use `@VisibleForTesting` from Guava where appropriate
- **Null returns**: Return `null` (not exceptions) from `removeFirst`/`removeLast` when empty, per assignment spec
- **Javadoc**: Required on public methods; use `@author` and `@since` tags

### Comments
- The codebase contains **bilingual comments** (Chinese and English) — this is intentional and part of the author's learning style. Do not remove or translate them.
- Inline comments explain reasoning and learning notes, not just what the code does

### Pattern: Defensive Copy
When returning internal data structures, always return a copy to prevent mutation:
```java
public TimeSeries countHistory(String word) {
    return new TimeSeries(internalMap.get(word), MIN_YEAR, MAX_YEAR); // defensive copy
}
```

### Pattern: Sentinel Node
`LinkedListDeque61B` uses a circular sentinel:
```java
Node sentinel = new Node(null, null, null);
sentinel.next = sentinel;
sentinel.prev = sentinel;
```

---

## Git Workflow

### Branch Convention
- Development branches created by Claude follow the pattern: `claude/<description>-<session-id>`
- The main working branch is `master`
- Always push to the designated feature branch, never directly to `master`

### Commit Message Style
Recent commits show a bilingual style with Chinese summaries and English technical terms:
```
lab08 LLRB 更新flipColors方法的逻辑
Project2A, 完成TimeSeries 类
Project1A, 优化TimeSeries实现
```

Use descriptive messages that identify the assignment and what changed.

### Gitignore Highlights
The following are intentionally excluded from git:
- `**/out/`, `**/bin/` — compiled output
- `**/.idea/**`, `*.iml` — IntelliJ project files
- `**/.vscode/` — VS Code settings
- `Projects/proj2a/data/*`, `Projects/proj2b/data/*` — large data files
- Various CSV and TXT dataset files (ngrams data)

---

## Assignment Progress (as of last update)

| Assignment | Status |
|-----------|--------|
| hw0a | ✅ Complete |
| hw0b | ✅ Complete |
| hw2 (Percolation) | ✅ Complete |
| lab01–lab08 | ✅ Complete |
| lab09–lab11 | ⬜ In progress / incomplete |
| proj0 (2048) | ✅ Complete |
| proj0_hardmode | ⬜ Incomplete |
| proj1a (LinkedListDeque61B) | ✅ Complete |
| proj1b (ArrayDeque61B) | ✅ Complete |
| proj2a (NGrams) | ⬜ In progress — TimeSeries done, NGramMap stubbed |
| proj2b (Wordnet/Hyponyms) | ⬜ Not started |
| proj3 (BYOW) | ⬜ Not started |

---

## Important Warnings for AI Assistants

1. **Do not add a build system** (Maven, Gradle, etc.) — the project uses raw classpaths and JARs.
2. **Do not delete bilingual comments** — they are intentional learning notes.
3. **Do not modify test files** unless explicitly asked — tests are often provided by the course.
4. **Data files for proj2 are gitignored** — if code references them, they must be downloaded per the spec, not committed.
5. **Do not change package structure** without verifying the spec allows it — the autograder expects specific package names.
6. **The `library-sp25/` directory is a git submodule** — do not modify files inside it.
7. **`TODO` comments** in stub files (like `NGramMap.java`) mark student work to be implemented — do not remove TODOs unless the method is fully implemented.
8. **Assignment specs** are at `https://sp25.datastructur.es/` — consult them before changing interfaces or method signatures.
