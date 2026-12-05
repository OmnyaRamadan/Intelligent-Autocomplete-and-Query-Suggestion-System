# Intelligent Autocomplete and Query Suggestion System

An intelligent autocomplete system that suggests the **Top 5 most frequent words** based on a user-entered prefix. This project implements and compares four fundamental data structures and algorithms: **Linear Search, Trie, Hash Table, and Heap**.

## Project Overview

Autocomplete systems are widely used in search engines, text editors, and online applications to help users find words and complete queries efficiently.

The goal of this project is to build a system that:
- Accepts a word prefix from the user.
- Finds all vocabulary words that start with the entered prefix.
- Ranks matching words according to their frequency.
- Returns the Top 5 suggestions.
- Compares the performance of Linear Search and Trie-based prefix searching.

## Implemented Algorithms and Data Structures

This project uses four methods:

| Method | Purpose | Description |
|---|---|---|
| **Linear Search** | Prefix Searching | Scans the vocabulary to find words that start with the entered prefix. |
| **Trie** | Prefix Searching | Uses a tree-based structure to efficiently navigate prefixes and find matching words. |
| **Hash Table** | Frequency Storage | Stores each word and its frequency using a Python dictionary (`word → count`). |
| **Heap** | Top 5 Ranking | Uses `heapq.nsmallest()` to retrieve the five highest-frequency matching words. |

### How They Work Together

1. The **Hash Table** stores the vocabulary and word frequencies.
2. **Linear Search** scans the vocabulary to find matching prefixes.
3. **Trie** uses character paths to locate matching prefixes.
4. Both search approaches use the same **Heap-based ranking function** to return the Top 5 suggestions.

This design allows a consistent comparison between Linear Search and Trie because both use the same frequency data and ranking method.

## Dataset

The project uses a word-frequency CSV dataset.

**Expected file:** `unigram_freq.csv`

**Required columns:**

| Column | Description |
|---|---|
| `word` | The vocabulary word |
| `count` | The frequency of the word |

The dataset is provided as an external input file, so users can upload their own compatible CSV dataset.

### Data Preprocessing

Before building the data structures, the notebook performs the following operations:

- Removes rows with missing words or frequencies.
- Converts words to lowercase.
- Removes surrounding whitespace.
- Keeps alphabetic words (`a–z`).
- Converts frequencies to numeric values.
- Combines duplicate normalized words by summing their frequencies.

## Technologies Used

- **Python**
- **Pandas** – Dataset loading and preprocessing.
- **Heapq** – Heap-based Top 5 selection.
- **IPython Widgets** – Interactive file upload and autocomplete interface.
- **Matplotlib** – Performance visualization.
- **Time** – Execution-time measurement.
- **Tracemalloc** – Approximate memory-consumption measurement.

## Project Structure

```text
Intelligent-Autocomplete/
│
├── Project_2_Intelligent_Autocomplete_4_Methods_Input_File.ipynb
├── unigram_freq.csv
└── README.md
```

*Note: The dataset file is an external input. It may be added to the repository or uploaded separately when running the notebook.*

## Installation and Requirements

Make sure Python and Jupyter Notebook are installed.

Install the required libraries:

```bash
pip install pandas matplotlib ipywidgets notebook
```

## How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

2. Navigate to the project directory:

```bash
cd YOUR-REPOSITORY
```

3. Install the required libraries:

```bash
pip install pandas matplotlib ipywidgets notebook
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the project notebook:

`Project_2_Intelligent_Autocomplete_4_Methods_Input_File.ipynb`

6. Run the notebook cells from top to bottom.

7. In Section 2, upload your CSV dataset containing the `word` and `count` columns.

8. Continue running the cells to preprocess the dataset, construct the data structures, test autocomplete, and evaluate performance.

## Interactive Autocomplete Demo

The notebook provides an interactive interface where users can:

- Type a prefix.
- Select either Linear Search or Trie.
- View the Top 5 matching suggestions.
- See each suggested word's frequency.

**Example:**

Input prefix:

```text
comp
```

Possible matching suggestions:

```text
computer
company
complete
common
community
```

*The actual suggestions and their order depend on the uploaded dataset and word frequencies.*

## Performance Evaluation

The project evaluates both prefix-search approaches using the same dataset and ranking function.

The evaluation includes:

- **Query Execution Time:** Measures the time required to retrieve suggestions.
- **Vocabulary Size:** Examines performance with increasing vocabulary sizes.
- **Build Time:** Measures the time needed to construct the Hash Table and Trie.
- **Memory Consumption:** Compares the memory used by the Hash Table, Trie, and combined Trie approach.
- **Result Validation:** Checks that both search methods return identical Top 5 suggestions.

The notebook also generates performance tables and charts to help interpret the results.

## Time and Space Complexity

Let:

- `V` = Number of words in the vocabulary.
- `C` = Total number of characters across all words.
- `P` = Length of the entered prefix.
- `M` = Number of words matching the prefix.
- `K` = Number of requested suggestions (K = 5).

| Method | Time Complexity | Space Complexity |
|---|---|---|
| Linear Search | `O(V × P)` simplified bound | `O(V)` shared Hash Table + `O(M)` temporary matches |
| Trie | `O(P + matching-subtree traversal)` | `O(C)` |
| Hash Table | `O(1)` average exact lookup; `O(V)` average build | `O(V)` |
| Heap | `O(M log K)` | `O(K)` |

**Note:** Trie search includes traversal of the matching subtree to collect candidate words. Therefore, its query time depends not only on prefix length but also on the number of matching words.

## Expected Outcomes

- **Linear Search:** Simple to implement, but scans the entire vocabulary for every query.
- **Trie:** Uses additional memory and construction time but provides a dedicated prefix-search index.
- **Hash Table:** Provides efficient word-frequency storage and average constant-time exact lookup.
- **Heap:** Efficiently selects the Top 5 suggestions without fully sorting all matching candidates.

The experiments demonstrate the trade-offs between searching speed, construction time, and memory consumption.

## Project Objective

The main objective is to understand how different data structures and algorithms can be combined to build an efficient autocomplete system and evaluate their performance using practical experiments.

---

**Project:** Project 2 – Intelligent Autocomplete and Query Suggestion System  
**Language:** Python  
**Format:** Jupyter Notebook
