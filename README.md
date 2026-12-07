# Assignment 1: Detecting Scientific Conflicts with Prompting

**Course:** Engineering with Generative AI  
**Semester:** Winter Semester 2026/27

## 1\. Project Overview

This project investigates whether Large Language Models (LLMs)
can identify and explain scientific disagreements between pairs
of research papers using prompting techniques.

Three scientific paper pairs are examined using two prompting
strategies: zero-shot prompting and structured comparison prompting.

## 2\. Research Paper Pairs

### Pair 1: Reinforcement Learning and LLM Reasoning

* Paper A: Does Reinforcement Learning Really Incentivize
Reasoning Capacity in LLMs Beyond the Base Model? (2025)
* Paper B: ProRL: Prolonged Reinforcement Learning Expands
Reasoning Boundaries in Large Language Models (2025)
* Conflict: Whether reinforcement learning can expand LLM
reasoning capabilities beyond the base model.

### Pair 2: Attention and Explainability

* Paper A: Attention is not Explanation (2019)
* Paper B: Attention is not not Explanation (2019)
* Conflict: Whether attention weights can provide meaningful
explanations of model predictions.

### Pair 3: Self-Correction in LLMs

* Paper A: Self-Refine: Iterative Refinement with Self-Feedback (2023)
* Paper B: Large Language Models Cannot Self-Correct Reasoning Yet (2024)
* Conflict: Whether LLMs can improve their outputs through
self-generated feedback, particularly in reasoning tasks.

## 3\. Prompting Strategies

Two prompting strategies were evaluated:

1. Zero-shot prompting: Directly asks the LLM to identify
and classify the disagreement.
2. Structured comparison prompting: Asks the LLM to compare
research questions, claims, evidence, methodology and scope.

The same paper abstracts were used for both strategies.

## 4\. Project Structure

* `Assignment\_1\_Detecting\_Scientific\_Conflicts.ipynb`

  * Main Colab notebook.
* `paper\_texts/`

  * Paper metadata and abstracts.
* `gold\_labels/`

  * Reference answers for all three pairs.
* `prompts/`

  * Six generated prompts.
* `outputs/`

  * Six model response JSON files.
* `evaluation/`

  * Validation and evaluation CSV files.
* `Assignment\_1\_Report.pdf`

  * Final assignment report.

## 5\. How to Run

1. Open the notebook in Google Colab.
2. Run the cells in order.
3. The notebook creates the paper-pair data, gold labels
and six prompts.
4. Submit each generated prompt manually to ChatGPT.
5. Copy each model response into the corresponding
`model\_outputs` entry in the notebook.
6. Run the validation and evaluation cells.
7. The JSON outputs and evaluation files are saved in
the project folders.

## 6\. Tools Used

* Python
* Google Colab
* pandas
* JSON
* ChatGPT for prompt execution and response generation

## 7\. Experimental Limitation

The model interaction was performed manually through ChatGPT.
The notebook prepares prompts, stores responses and performs
validation and evaluation. It does not automatically invoke
an LLM API.

The experiment uses abstracts rather than the complete papers.
Therefore, some methodological and experimental details may
be missing from the model's input.

## 8\. Reproducibility

The prompts, gold labels and model outputs are stored in the
repository. Model responses may vary depending on the model
version and generation settings.

