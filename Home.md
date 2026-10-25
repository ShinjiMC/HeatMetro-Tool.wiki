# Task Definitions and Experimental Procedure

This document outlines the experimental tasks designed to evaluate and compare the effectiveness and usability of **HeatMetro** against a **Manual IDE** approach.

**Methodology:**
The primary objective of this evaluation is to contrast the visual analytics provided by HeatMetro with traditional manual methods. In the Manual IDE approach, the user is presented with the task requirements and must independently clone the repository, utilize tools like Visual Studio Code or GitHub's native search to navigate the codebase, and, if necessary, manually generate or interpret coverage reports to find the requested information. Conversely, the HeatMetro variants utilize the tool's built-in visualizations and metrics.

To mitigate potential learning or fatigue effects, the experiment features two equivalent complexity variants (A and B) for each task, applied across various open-source repositories (`JSON-java`, `jpacman-framework`, `kagome`, `conc`, `commons-dbcp`, `commons-cli`).

**Research Questions (RQs):**
*   **RQ1 (Analytical Effectiveness):** How accurately can developers identify isolated structural anomalies (churn, complexity, coverage) and prioritize active Test Debt using the visualization platform compared to traditional manual workflows? *(Metrics: Correctness, Precision, Recall, F1-Score)*
*   **RQ2 (Usability & Learnability):** How do users perceive the usability and learnability of the interactive 3D environment when navigating multidimensional software metrics? *(Metric: System Usability Scale - SUS)*
*   **RQ3 (Cognitive Load):** To what extent does the visual aggregation of heterogeneous metrics reduce the mental effort required to perform complex architectural inspections? *(Metric: NASA Task Load Index - NASA-TLX)*

---

## Task 1: Historical Evolution Analysis
*Detecting temporal anomalies by locating files with massive code churn and identifying specific topological events, such as file additions or deletions.*

### Task 1.1: Identification of High Churn

| Variant A | Variant B |
| :--- | :--- |
| Analyzing the latest changes in the `JSON-java` repository, navigate to the `src/main/java/org/json` path. Your objective is to identify anomalies in the volume of changes. Which of the following files registered a Churn (sum of added + deleted lines) greater than 1000 lines in the most recently analyzed commit? | Analyzing the latest changes in the `jpacman-framework` repository, navigate to the `src/main/java/nl/tudelft/jpacman/level` path. Identify the file that has recently undergone massive modifications. Which of the following files registered a Churn (sum of added + deleted lines) greater than 125 lines in the most recently analyzed commit? |

**Options:**
| Variant A Options | Variant B Options |
| :--- | :--- |
| • XML.java<br>• JSONTokener.java<br>• JSONArray.java<br>• JSONObject.java<br>• JSONML.java<br>• JSONPointerException.java | • Player.java<br>• MapParser.java<br>• LevelFactory.java<br>• Level.java<br>• CollisionMap.java<br>• CollisionInteractionMap.java |

---

### Task 1.2: Detection of Topological Events

| Variant A | Variant B |
| :--- | :--- |
| Observe the temporal evolution of the `src/main/java/nl/tudelft/jpacman/npc/ghost` package in the `jpacman-framework` repository. Select the exact Commit Hash (or Date) in which files were deleted within that specific folder. | Observe the temporal evolution of the `src/main/java/org/json` package in the `JSON-java` repository. Select the exact Commit Hash (or Date) in which new files were added within that specific folder. |

**Options:**
| Variant A Options | Variant B Options |
| :--- | :--- |
| • a2674dbe2 Apr 22, 2018<br>• dbc23c48a Apr 21, 2017<br>• 482e82ba5 Apr 24, 2018<br>• 96eec20b7 Apr 10, 2016<br>• 722a0381b Apr 11, 2017 | • 63625b3c6 Mar 5, 2024<br>• d335447ab Mar 22, 2024<br>• 6529a7e53 Apr 28, 2024<br>• 4bbbe7744 Jan 12, 2025<br>• 39e8ead7c Oct 23, 2025 |

---

## Task 2: Architecture Comprehension
*Filtering components based on multiple simultaneous structural metrics, requiring participants to identify low-profile classes or locate the densest architectures.*

### Task 2.1: Identification of Low-Profile Components

| Variant A | Variant B |
| :--- | :--- |
| Navigate specifically to the `/filter` package in the `ikawaha/kagome` repository. Observe the non-test files. Select from the list all files that visually appear to be Low (fewer than 6 methods) but have a visible Base (at least 1 attribute). | Navigate specifically to the `/pool` package in the `sourcegraph/conc` repository. Observe the non-test files. Select from the list all files that visually appear to be Low (fewer than 8 methods) but have a visible Base (at least 1 attribute). |

**Options:**
| Variant A Options | Variant B Options |
| :--- | :--- |
| • sentence_splitter.go<br>• ja/loader.go<br>• ja/filter.go<br>• word.go<br>• filter.go<br>• pos.go | • result_error_pool.go<br>• result_context_pool.go<br>• context_pool.go<br>• error_pool.go<br>• pool.go<br>• result_pool.go |

---

### Task 2.2: Detection of Structural Density

| Variant A | Variant B |
| :--- | :--- |
| Enter the `/tokenizer` package in the `kagome` repository. The objective is to find the "heaviest" file in the group. Visually identify the building that maximizes the combination of these two characteristics:<br><br>1. Very WIDE base (Contains several buildings on the same plane).<br>2. Very DARK/INTENSE color (Lines of Code > 200).<br><br>Do not rely solely on height; look for density (Width + Color). | Enter the `/pool` and `/panics` packages in the `conc` repository. The objective is to find the "heaviest" file among these groups. Visually identify the building that maximizes the combination of these two characteristics:<br><br>1. Very WIDE base (Contains several buildings on the same plane).<br>2. Very DARK/INTENSE color (Lines of Code > 50).<br><br>Do not rely solely on height; look for density (Width + Color). |

**Options:**
| Variant A Options | Variant B Options |
| :--- | :--- |
| • token.go<br>• lattice/lattice.go<br>• lattice/node.go<br>• tokenizer.go<br>• lattice/mem/pool.go | • pool/pool.go<br>• pool/result_pool.go<br>• pool/context_pool.go<br>• panics/panics.go<br>• panics/try.go |

---

## Task 3: Coverage Analysis
*Diagnosing verification gaps by identifying orphan code entirely untouched by test suites and analyzing temporal quality trends.*

### Task 3.1: Detection of Orphan Code

| Variant A | Variant B |
| :--- | :--- |
| Analyze the `src/main/java/org/apache/commons/cli/help` package in the `commons-cli` repository. Identify which files are not being touched by any test (neither successful nor failed). | Analyze the `src/main/java/org/apache/commons/dbcp2/datasources` package in the `commons-dbcp` repository. Identify which files are not being touched by any test (neither successful nor failed). |

**Options:**
| Variant A Options | Variant B Options |
| :--- | :--- |
| • package-info.java<br>• Help.java<br>• HelpFormatter.java<br>• FilterHelpAppendable.java<br>• OptionFormatter.java | • package-info.java<br>• PerUserPoolDataSourceFactory.java<br>• Jdbc41Bridge.java<br>• ConnectionFactory.java<br>• BasicDataSourceMXBean.java |

---

### Task 3.2: Temporal Trend Analysis

| Variant A | Variant B |
| :--- | :--- |
| Analyze the `src/main/java/org/apache/commons/dbcp2/managed` package in the `commons-dbcp` repository. Compare the situation over the last 30 days. Determine whether the number of tests associated with the `TransactionContext.java` and `DataSourceXAConnectionFactory.java` files increased, decreased, or remained the same (reflected in the coverage percentage of those files). | Analyze the `src/main/java/org/apache/commons/cli/help` package in the `commons-cli` repository. Compare the situation over the last 3 months. Determine whether the number of tests associated with the `Util.java` and `TextStyle.java` files increased, decreased, or remained the same (reflected in the coverage percentage of those files). |

**Options:**
| Variant A Options | Variant B Options |
| :--- | :--- |
| • TransactionContext.java Increased<br>• No change<br>• TransactionContext.java Decreased<br>• DataSourceXAConnectionFactory Increased<br>• DataSourceXAConnectionFactory Decreased | • Util.java Increased<br>• Util.java Decreased<br>• TextStyle.java Increased<br>• TextStyle.java Decreased<br>• No change |

---

## Task 4: Active Test Debt
*An integrative challenge requiring users to isolate components intersecting a specific criticality factor with low verification ratios, contrasting visual filtering against manual cross-referencing.*

### Task 4.1: Prioritization of Refactoring and Trends

| Variant A | Variant B |
| :--- | :--- |
| Navigate the `JSON-java` repository using HeatMetro. Your team has limited resources and must refactor the most dangerous code. Your objective is to find the file that represents the highest "Active Coverage Debt".<br><br>Search for the file that simultaneously meets these conditions:<br>1. Complexity: It is a file with high cyclomatic complexity.<br>2. Coverage: It has low coverage (≤ 80% / Color close to Red). | Navigate the `kagome` repository. Using HeatMetro's analytical panel, perform a diagnosis on the `/filter` folder. Objective:<br><br>1. Indicate how much the coverage varied from its highest point in the last year.<br>2. Identify which specific criticality factor is most affecting the technical debt of the current module. |

**Options:**
| Variant A Options | Variant B Options |
| :--- | :--- |
| • StringBuilderWriter.java<br>• JSONException.java<br>• JSONStringer.java<br>• XML.java<br>• XMLParserConfiguration.java | • -6.4% in filter and 5.6% complexity debt<br>• 0% in filter and 0% coupling debt<br>• -5% in filter and -2% churn debt<br>• -3.2% in filter and -5% issues debt<br>• -2.7% in filter and -9% authors debt |