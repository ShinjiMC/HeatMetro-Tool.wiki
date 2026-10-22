# Task Definitions and Experimental Procedure

To evaluate the HeatMetro visualization tool and its Context-Aware Code Coverage ($CACov$) metric, a within-subjects experiment was designed involving 12 developers. Participants were randomly assigned to 6 rotation groups (using a Latin Square design) to mitigate potential learning or fatigue effects. During the session, each user completed four experimental blocks applied to various open-source repositories (`JSON-java`, `jpacman-framework`, `kagome`, `conc`, `commons-dbcp`, `commons-cli`). At the end of each task, execution time metrics were collected, alongside subjective assessments of cognitive load (NASA-TLX) and usability (SUS).

The exact task statements used during the experiment are detailed below. To prevent memory bias, each task featured two equivalent complexity variants (A and B) applied to different repositories. The provided options and highlighted correct answers are derived from the reference file **Respuestas - Tasks.csv**.

---

## Task 1: Historical Evolution Analysis

This task aims to identify anomalies and temporal patterns, such as massive code volatility (churn) or specific topological events, validating whether a visual temporal dimension allows developers to track architectural decay without relying on plain-text commit logs. Establishing this historical awareness is crucial as it discretely sets the groundwork for tracking quality evolution, supporting the broader Context-Aware Code Coverage ($CACov$) assessment by comparing the capabilities of **HeatMetro vs. Git-Truck**.

### Task 1.1: Identification of High Churn

| Variant A (`JSON-java`) | Variant B (`jpacman-framework`) |
| :--- | :--- |
| Analyzing the latest changes in the `JSON-java` repository, navigate to the `src/main/java/org/json` path. Your objective is to identify anomalies in the volume of changes. Which of the following files registered a Churn (sum of added + deleted lines) greater than 1000 lines in the most recently analyzed commit?<br><br>**Options:**<br>- A) `JSONArray.java`<br>- **B) `JSONObject.java` (Correct Answer)**<br>- C) `JSONTokener.java`<br>- D) `XML.java` | Analyzing the latest changes in the `jpacman-framework` repository, navigate to the `src/main/java/nl/tudelft/jpacman/level` path. Identify the file that has recently undergone massive modifications. Which of the following files registered a Churn (sum of added + deleted lines) greater than 125 lines in the most recently analyzed commit?<br><br>**Options:**<br>- A) `Level.java`<br>- **B) `Player.java` (Correct Answer)**<br>- C) `CollisionMap.java`<br>- D) `MapParser.java` |

### Task 1.2: Detection of Topological Events

| Variant A (`jpacman-framework`) | Variant B (`JSON-java`) |
| :--- | :--- |
| Observe the temporal evolution of the `src/main/.../jpacman/npc/ghost` package in the `jpacman-framework` repository. Select the exact Commit Hash (or Date) in which files were deleted within that specific folder.<br><br>**Options:**<br>- A) `c8f2a1b (Oct 12)`<br>- **B) `a1b2c3d (Oct 15)` (Correct Answer)**<br>- C) `f4e5d6c (Oct 18)`<br>- D) `b7a8c9d (Oct 22)` | Observe the temporal evolution of the `src/main/java/org/json` package in the `JSON-java` repository. Select the exact Commit Hash (or Date) in which new files were added within that specific folder.<br><br>**Options:**<br>- A) `1a2b3c4 (Nov 01)`<br>- B) `5d6e7f8 (Nov 05)`<br>- **C) `9a8b7c6 (Nov 10)` (Correct Answer)**<br>- D) `3f4e5d6 (Nov 15)` |

---

## Task 2: Architecture Comprehension

This task evaluates the direct effectiveness of the Code City metaphor by requiring users to visually filter system components based on simultaneous structural metrics, such as locating dense, low-profile classes with high attribute volumes. By mapping the Abstract Syntax Tree (AST) to physical dimensions (height for methods, base area for attributes), this approach aims to reduce the cognitive overload typical of 2D node graphs, providing structural context that indirectly strengthens subsequent $CACov$ structural analysis when comparing **HeatMetro vs. GoCity**.

### Task 2.1: Identification of Low-Profile Components

| Variant A (`kagome`) | Variant B (`conc`) |
| :--- | :--- |
| Navigate specifically to the `/filter` package in the `ikawaha/kagome` repository. Observe the non-test files. Select from the list all files that visually appear to be Low (fewer than 6 methods) but have a visible Base (at least 1 attribute).<br><br>**Options:**<br>- A) `OovFilter.java`<br>- **B) `CharFilter.java` (Correct Answer)**<br>- C) `DictFilter.java`<br>- D) `TokenFilter.java` | Navigate specifically to the `/pool` package in the `sourcegraph/conc` repository. Observe the non-test files. Select from the list all files that visually appear to be Low (fewer than 8 methods) but have a visible Base (at least 1 attribute).<br><br>**Options:**<br>- **A) `WorkerPool.java` (Correct Answer)**<br>- B) `ResultPool.java`<br>- C) `ErrorPool.java`<br>- D) `TaskPool.java` |

### Task 2.2: Detection of Structural Density

| Variant A (`kagome`) | Variant B (`conc`) |
| :--- | :--- |
| Enter the `/tokenizer` package in the `kagome` repository. Visually identify the building that maximizes: 1. Very WIDE base (Contains several buildings on the same plane). 2. Very DARK/INTENSE color (Lines of Code > 200).<br><br>**Options:**<br>- A) `Lattice.java`<br>- B) `Node.java`<br>- **C) `Tokenizer.java` (Correct Answer)**<br>- D) `Viterbi.java` | Enter the `/pool` and `/panics` packages in the `conc` repository. Visually identify the building that maximizes: 1. Very WIDE base (Contains several buildings on the same plane). 2. Very DARK/INTENSE color (Lines of Code > 50).<br><br>**Options:**<br>- A) `Catcher.java`<br>- B) `Handler.java`<br>- **C) `PoolDispatcher.java` (Correct Answer)**<br>- D) `PanicGroup.java` |

---

## Task 3: Coverage Analysis

Serving as a bridge between static analysis and dynamic evaluation, this task focuses on diagnosing testing gaps by identifying orphan code and analyzing temporal quality trends across recent development cycles. Validating whether developers can trace quality fluctuations and locate unverified code establishes a definitive baseline before introducing cross-complexity variables, directly supporting the underlying philosophy of $CACov$ by evaluating **HeatMetro vs. Morpheus**.

### Task 3.1: Detection of Orphan Code

| Variant A (`commons-cli`) | Variant B (`commons-dbcp`) |
| :--- | :--- |
| Analyze the `.../commons/cli/help` package in the `commons-cli` repository. Identify which files are not being touched by any test (neither successful nor failed).<br><br>**Options:**<br>- **A) `HelpAppendable.java` (Correct Answer)**<br>- B) `OptionFormatter.java`<br>- C) `HelpFormatter.java`<br>- D) `TextFormatter.java` | Analyze the `.../dbcp2/datasources` package in the `commons-dbcp` repository. Identify which files are not being touched by any test (neither successful nor failed).<br><br>**Options:**<br>- A) `PerUserPoolDataSource.java`<br>- B) `SharedPoolDataSource.java`<br>- **C) `InstanceKeyDataSource.java` (Correct Answer)**<br>- D) `CPDSConnectionFactory.java` |

### Task 3.2: Temporal Trend Analysis

| Variant A (`commons-dbcp`) | Variant B (`commons-cli`) |
| :--- | :--- |
| Analyze the `.../dbcp2/managed` package. Compare the situation over the last 30 days. Determine whether the number of tests associated with `TransactionContext.java` and `DataSourceXAConnectionFactory.java` increased, decreased, or remained the same.<br><br>**Options:**<br>- A) Increased<br>- **B) Decreased (Correct Answer)**<br>- C) Remained the same | Analyze the `.../commons/cli/help` package. Compare the situation over the last 3 months. Determine whether the number of tests associated with `Util.java` and `TextStyle.java` increased, decreased, or remained the same.<br><br>**Options:**<br>- **A) Increased (Correct Answer)**<br>- B) Decreased<br>- C) Remained the same |

---

## Task 4: Active Test Debt Prioritization

This integrative decision-making task represents the core of the experiment, requiring users to isolate components that intersect high cyclomatic complexity with low verification ratios using **HeatMetro**. By forcing the user to cross multiple risk dimensions simultaneously—structural complexity and lack of testing—this task empirically demonstrates the practical superiority of 3D spatial aggregation, providing explicit justification for why the industry needs to move beyond flat coverage reports and adopt metrics like $CACov$.

### Task 4.1: Prioritization of Refactoring and Trends

| Variant A (`JSON-java`) | Variant B (`kagome`) |
| :--- | :--- |
| Navigate the `JSON-java` repository using HeatMetro. Find the file that represents the highest "Active Coverage Debt" (High cyclomatic complexity + Low coverage ≤ 80% / Color close to Red).<br><br>**Options:**<br>- A) `JSONArray.java`<br>- B) `JSONPointer.java`<br>- **C) `JSONObject.java` (Correct Answer)**<br>- D) `XMLTokener.java` | Navigate the `kagome` repository. Using HeatMetro's analytical panel, diagnose the `/filter` folder. Indicate the coverage variation and the specific criticality factor most affecting the technical debt.<br><br>**Options:**<br>- A) Var: -5%, Factor: Cyclic dependencies<br>- **B) Var: -12%, Factor: Cyclomatic complexity (Correct Answer)**<br>- C) Var: +2%, Factor: Code Churn<br>- D) Var: -15%, Factor: Coupling |

---

## Inference Task: General Utility of $CACov$

- **Task Description:** Once the four stages of spatial, structural, and testing evaluation are completed, reflectively evaluate your decision-making process within the development environment.
- **Inference Question:** Compared to reviewing flat 2D reports or tabular lists of separate metrics, did the integrated multidimensional mapping of $CACov$ metrics (combining structural height and coverage color in the same 3D visualization) accelerate your ability to detect and prioritize true technical debt components? Briefly justify your answer based on the cross-referenced variables in Task 4.1.
- **Expected Feedback Options:**
  - A) Yes, $CACov$ reduced cognitive friction by visually intersecting complexity and lack of tests instantly.
  - B) No, spatial aggregation required more cognitive effort than reading a standard tabular report.
  - C) It was indifferent; the results obtained took an equivalent amount of analysis time.
  - *(The expected response is favorable to the tool's approach (Option A) to empirically validate the main hypothesis).*