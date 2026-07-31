# EvoSuite vs. Developer-Written Tests on Defects4J

**Comparative evaluation of automated test generation (EvoSuite) against developer-written JUnit tests on real buggy Java projects from the Defects4J dataset.**

| | |
|---|---|
| **Focus** | Automated Unit Test Generation · Coverage Analysis · Search-Based Testing |
| **Projects** | Apache Commons **Collections** (bug 28b) · Apache Commons **JXPath** (bug 22b) |
| **Tools** | EvoSuite 1.0.6 · Defects4J · JUnit 4 · JaCoCo (IntelliJ coverage) · Maven |
| **Language** | Java 8 |

---

## Overview

This project reproduces a standard **automated test generation evaluation**: two real-world buggy projects are checked out from the Defects4J mutation benchmark, unit tests are generated automatically with **EvoSuite** (a search-based test generation tool), and the generated suite is compared against the **developer-written tests** shipped with each project.

The comparison is quantified using:

- **Line coverage** — proportion of executable lines exercised
- **Method coverage** — proportion of methods invoked

## Key Results

| Project | EvoSuite Test Classes | EvoSuite Avg. Coverage (line/branch/...) |
|---------|----------------------|-------------------------------------------|
| Collections 28b | 263 | 68.5% across 694 target classes |
| JXPath 22b | 151 | 85.2% across 279 target classes |

> Numbers are averaged from `evosuite-report/statistics.csv` (criterion: LINE;BRANCH;EXCEPTION;WEAKMUTATION;OUTPUT;METHOD;METHODNOEXCEPTION;CBRANCH).

**What the analysis shows:**

- EvoSuite reliably **matches or exceeds** developer-written line coverage on utility-heavy classes, because its search-based algorithm explores boundary conditions and unexpected inputs systematically.
- EvoSuite-generated tests are often **harder to read and maintain** — auto-generated values and dense assertions make them less suitable as living documentation.
- EvoSuite struggles with classes that have **complex external dependencies** or require very specific domain input sequences within a bounded search budget.

**Takeaway:** automated generation complements (does not replace) developer-written tests — combine both for strong coverage and maintainability.

## Repository Structure

```
evosuite-defects4j-comparison/
├── README.md                        # this file
├── reports/                         # analysis reports (PDF)
│   ├── Analysis_Report_EvoSuite_vs._developer-written_tests.pdf
│   └── Analysis_Report_EvoSuite_vs._developer-written_tests2.pdf
├── collection_28_buggy/             # Defects4J Collections 28b
│   ├── pom.xml
│   ├── src/main/java                 # source under test
│   ├── src/test/java                 # developer-written tests
│   ├── evosuite-tests/               # EvoSuite-generated tests (263 classes)
│   └── evosuite-report/statistics.csv
└── jxpath_22_buggy/                 # Defects4J JXPath 22b
    ├── pom.xml
    ├── src/java                      # source under test
    ├── src/test                      # developer-written tests
    ├── evosuite-tests/               # EvoSuite-generated tests (151 classes)
    └── evosuite-report/statistics.csv
```

## Getting Started (Full Setup Guide)

### Prerequisites

| Tool | Version | Why |
|------|---------|-----|
| JDK | **8** (required — the Defects4J projects target Java 8) | compile & run |
| Maven | 3.6+ | build the projects |
| EvoSuite | 1.0.6 | test generation |
| Defects4J | latest | checkout buggy projects |
| Docker (optional) | — | reproducible Linux environment |

> ⚠️ All three Defects4J buggy projects require **Java 8**. Generated tests must not use lambdas, modules, records, text blocks, or any Java 9+ API.

### Step 1 — Install Defects4J

```bash
git clone https://github.com/rjust/defects4j.git
cd defects4j
./init.sh                # downloads framework deps; requires Perl + curl
export PATH=$PATH:$PWD/framework/bin
export D4J_HOME=$PWD
```

Verify:

```bash
defects4j info -p Collections
```

### Step 2 — Checkout the Buggy Projects

```bash
defects4j checkout -p Collections -v 28b -w collection_28_buggy
defects4j checkout -p JXPath    -v 22b -w jxpath_22_buggy
```

(`28b` / `22b` = buggy revision; the fixed revisions are `28f` / `22f`.)

### Step 3 — Compile

```bash
cd collection_28_buggy
defects4j compile

# Or with plain Maven:
mvn clean compile
```

### Step 4 — Run the Developer-Written Tests

```bash
mvn test                 # runs src/test/java (developer tests)
mvn test -Dtest="CollectionUtilsTest*"   # run a single test class
```

### Step 5 — Generate Tests with EvoSuite

```bash
# Export the test classpath Defects4J manages:
CP=$(defects4j export -p cp.test)

java -jar evosuite-1.0.6.jar \
  -generateTests \
  -target target/classes \
  -projectCP "$CP" \
  -Dsearch_budget=15 \
  -criterion line:branch:exception
```

Generated tests land in `evosuite-tests/`, and a per-class coverage summary is written to `evosuite-report/statistics.csv`.

### Step 6 — Run the EvoSuite-Generated Tests

```bash
cp -r evosuite-tests/* src/test/java/
mvn test                 # now runs both suites
```

> EvoSuite test classes are self-contained (`*_ESTest.java` + `*_ESTest_scaffolding.java`) and work under plain JUnit 4.

### Step 7 — Measure Coverage

JaCoCo (add to `pom.xml`):

```xml
<plugin>
  <groupId>org.jacoco</groupId>
  <artifactId>jacoco-maven-plugin</artifactId>
  <version>0.8.8</version>
  <executions>
    <execution><goals><goal>prepare-agent</goal></goals></execution>
    <execution><id>report</id><phase>test</phase><goals><goal>report</goal></goals></execution>
  </executions>
</plugin>
```

```bash
mvn clean test
mvn jacoco:report        # → target/site/jacoco/index.html
```

Or load both projects in IntelliJ IDEA and use **Run with Coverage**.

### Step 8 — Summarize EvoSuite Coverage

```bash
# Per-class coverage already in evosuite-report/statistics.csv
awk -F',' 'NR>1 {s+=$3; n++} END {printf "avg coverage = %.1f%%\n", s/n*100}' \
  evosuite-report/statistics.csv
```

## Notes

- Defects4J itself is **not bundled** in this repository (large framework clone). Use the setup guide above to install it.
- The two top-level `collection_28_buggy/` and `jxpath_22_buggy/` folders are the raw Defects4J checkouts; the `evosuite-tests/` and `evosuite-report/` folders inside them are the EvoSuite outputs.
- Academic reference PDFs used for the analysis are intentionally excluded for copyright reasons.

## What This Project Demonstrates

- Operating the **Defects4J benchmark** (checkout → compile → export classpaths)
- Driving **EvoSuite** search-based test generation with bounded budgets
- Quantifying test quality via **coverage metrics** and comparing suites
- Reasoning about the **trade-offs of automated vs. manual test generation** (documented in the PDF reports)

---

*Course project for COMP4130 — Software Quality, Australian National University.*
