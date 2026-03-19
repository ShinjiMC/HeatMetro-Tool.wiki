# Task Definitions and Experimental Procedure

To evaluate the HeatMetro visualization tool, a within-subjects experiment was designed involving 12 developers. Participants were randomly assigned to 6 rotation groups (using a Latin Square design) to mitigate potential learning or fatigue effects. During the session, guided by a centralized web platform, each user completed four experimental blocks applied to various open-source repositories (`JSON-java`, `jpacman-framework`, `kagome`, `conc`, `commons-dbcp`, `commons-cli`). At the end of each task, execution time metrics were collected, alongside subjective assessments of cognitive load (NASA-TLX) and usability (SUS).

The exact task statements used during the experiment are detailed below. To prevent memory bias, each task featured two equivalent complexity variants (A and B) applied to different repositories.

---

## Table of Contents
* [Task 1: Historical Evolution Analysis](#task-1-historical-evolution-analysis)
  * [Task 1.1: Identification of High Churn](#task-11-identification-of-high-churn)
  * [Task 1.2: Detection of Topological Events](#task-12-detection-of-topological-events)
* [Task 2: Architecture Comprehension](#task-2-architecture-comprehension)
  * [Task 2.1: Identification of Low-Profile Components](#task-21-identification-of-low-profile-components)
  * [Task 2.2: Detection of Structural Density](#task-22-detection-of-structural-density)
* [Task 3: Coverage Analysis](#task-3-coverage-analysis)
  * [Task 3.1: Detection of Orphan Code](#task-31-detection-of-orphan-code)
  * [Task 3.2: Temporal Trend Analysis](#task-32-temporal-trend-analysis)
* [Task 4: Active Coverage Debt](#task-4-active-coverage-debt)
  * [Task 4.1: Prioritization of Refactoring and Trends](#task-41-prioritization-of-refactoring-and-trends)



---

## Task 1: Historical Evolution Analysis
Aimed at identifying anomalies and temporal patterns (RQ2). Participants were asked to detect files with a high volume of changes (Churn) and locate specific topological events (file addition or deletion) within the history.

### Task 1.1: Identification of High Churn

| Variant A | Variant B |
| :--- | :--- |
| Analyzing the latest changes in the `JSON-java` repository, navigate to the `src/main/java/org/json` path. Your objective is to identify anomalies in the volume of changes. Which of the following files registered a Churn (sum of added + deleted lines) greater than 1000 lines in the most recently analyzed commit? | Analyzing the latest changes in the `jpacman-framework` repository, navigate to the `src/main/java/nl/tudelft/jpacman/level` path. Identify the file that has recently undergone massive modifications. Which of the following files registered a Churn (sum of added + deleted lines) greater than 125 lines in the most recently analyzed commit? |

### Task 1.2: Detection of Topological Events

| Variant A | Variant B |
| :--- | :--- |
| Observe the temporal evolution of the `src/main/.../jpacman/npc/ghost` package in the `jpacman-framework` repository. Select the exact Commit Hash (or Date) in which files were deleted within that specific folder. | Observe the temporal evolution of the `src/main/java/org/json` package in the `JSON-java` repository. Select the exact Commit Hash (or Date) in which new files were added within that specific folder. |

---

## Task 2: Architecture Comprehension
Designed to evaluate effectiveness in hierarchical navigation (RQ1, RQ3). Participants had to visually filter components based on multiple simultaneous metric attributes, such as identifying low-profile classes or detecting areas of high structural density.

### Task 2.1: Identification of Low-Profile Components

| Variant A | Variant B |
| :--- | :--- |
| Navigate specifically to the `/filter` package in the `ikawaha/kagome` repository. Observe the non-test files. Select from the list all files that visually appear to be Low (fewer than 6 methods) but have a visible Base (at least 1 attribute). | Navigate specifically to the `/pool` package in the `sourcegraph/conc` repository. Observe the non-test files. Select from the list all files that visually appear to be Low (fewer than 8 methods) but have a visible Base (at least 1 attribute). |

### Task 2.2: Detection of Structural Density

| Variant A | Variant B |
| :--- | :--- |
| Enter the `/tokenizer` package in the `kagome` repository. The objective is to find the "heaviest" file in the group. Visually identify the building that maximizes the combination of these two characteristics:<br><br>1. Very WIDE base (Contains several buildings on the same plane).<br>2. Very DARK/INTENSE color (Lines of Code > 200).<br><br>Do not rely solely on height; look for density (Width + Color). | Enter the `/pool` and `/panics` packages in the `conc` repository. The objective is to find the "heaviest" file among these groups. Visually identify the building that maximizes the combination of these two characteristics:<br><br>1. Very WIDE base (Contains several buildings on the same plane).<br>2. Very DARK/INTENSE color (Lines of Code > 50).<br><br>Do not rely solely on height; look for density (Width + Color). |

---

## Task 3: Coverage Analysis
Focused on accuracy in detecting testing debt (RQ1). The tasks required identifying orphan code (without coverage) and analyzing quality trends over time in critical modules.

### Task 3.1: Detection of Orphan Code

| Variant A | Variant B |
| :--- | :--- |
| Analyze the `.../commons/cli/help` package in the `commons-cli` repository. Identify which files are not being touched by any test (neither successful nor failed). | Analyze the `.../dbcp2/datasources` package in the `commons-dbcp` repository. Identify which files are not being touched by any test (neither successful nor failed). |

### Task 3.2: Temporal Trend Analysis

| Variant A | Variant B |
| :--- | :--- |
| Analyze the `.../dbcp2/managed` package in the `commons-dbcp` repository. Compare the situation over the last 30 days. Determine whether the number of tests associated with the `TransactionContext.java` and `DataSourceXAConnectionFactory.java` files increased, decreased, or remained the same (reflected in the coverage percentage of those files). | Analyze the `.../commons/cli/help` package in the `commons-cli` repository. Compare the situation over the last 3 months. Determine whether the number of tests associated with the `Util.java` and `TextStyle.java` files increased, decreased, or remained the same (reflected in the coverage percentage of those files). |

---

## Task 4: Active Coverage Debt
An integrative task evaluating decision-making (RQ4). It required prioritizing refactoring efforts by locating components that presented coverage debt with a specific criticality factor.

### Task 4.1: Prioritization of Refactoring and Trends

| Variant A | Variant B |
| :--- | :--- |
| Navigate the `JSON-java` repository using HeatMetro. Your team has limited resources and must refactor the most dangerous code. Your objective is to find the file that represents the highest "Active Coverage Debt".<br><br>Search for the file that simultaneously meets these conditions:<br>1. Complexity: It is a file with high cyclomatic complexity.<br>2. Coverage: It has low coverage (≤ 80% / Color close to Red). | Navigate the `kagome` repository. Using HeatMetro's analytical panel, perform a diagnosis on the `/filter` folder. Objective:<br><br>1. Indicate how much the coverage varied from its highest point in the last year.<br>2. Identify which specific criticality factor is most affecting the technical debt of the current module. |