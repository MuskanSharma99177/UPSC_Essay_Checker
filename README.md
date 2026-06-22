# UPSC_Essay_Checker
# 📝 Multi-Agent UPSC Essay Evaluation System using LangGraph

A Multi-Agent AI application built using LangGraph, LangChain, and OpenAI that automatically evaluates UPSC-style essays across multiple dimensions and generates detailed feedback along with an overall score.

## 🚀 Overview

Traditional essay evaluation relies on a single evaluator reviewing all aspects of writing simultaneously. This project adopts a **Multi-Agent Architecture**, where specialized AI agents independently assess different qualities of an essay and collaborate to produce a comprehensive evaluation.

The system evaluates essays based on:

* Language Quality
* Depth of Analysis
* Clarity of Thought

A final evaluator agent consolidates the feedback from all agents and calculates an overall score.

---

## 🏗️ Architecture

```text
                     Essay
                       |
                     START
                  /    |    \
                 /     |     \
                ↓      ↓      ↓
         Language  Analysis  Clarity
            Agent    Agent    Agent
                \      |      /
                 \     |     /
                  \    |    /
                    Final
                    Agent
                      |
                     END
```

### Agent Responsibilities

#### 1. Language Evaluation Agent

Evaluates:

* Grammar
* Vocabulary
* Sentence Structure
* Writing Style

Outputs:

```python
{
    "feedback": "...",
    "score": 8
}
```

---

#### 2. Analysis Evaluation Agent

Evaluates:

* Depth of Analysis
* Critical Thinking
* Argument Strength
* Supporting Examples

Outputs:

```python
{
    "feedback": "...",
    "score": 7
}
```

---

#### 3. Clarity Evaluation Agent

Evaluates:

* Logical Flow
* Organization
* Clarity of Ideas
* Readability

Outputs:

```python
{
    "feedback": "...",
    "score": 9
}
```

---

#### 4. Final Evaluation Agent

Responsible for:

* Combining feedback from all evaluators
* Generating summarized feedback
* Computing average score

Example:

```python
scores = [8, 7, 9]

average_score = 8.0
```

---

## ⚡ Why Multi-Agent Architecture?

Instead of using a single prompt to evaluate every aspect of an essay, specialized agents focus on individual evaluation criteria.

### Benefits

* Better evaluation quality
* Separation of concerns
* Parallel execution
* Scalable architecture
* Easier maintenance and upgrades

---

## 🔄 LangGraph Workflow

The workflow uses parallel execution.

### Step 1

Essay is provided as input.

### Step 2

Three evaluation agents run simultaneously:

* Language Agent
* Analysis Agent
* Clarity Agent

### Step 3

Each agent returns:

* Feedback
* Score

### Step 4

LangGraph merges the scores using:

```python
Annotated[list[int], operator.add]
```

Example:

```python
[8] + [7] + [9]

↓

[8, 7, 9]
```

### Step 5

Final Agent generates:

* Overall Feedback
* Average Score

---

## 🛠️ Tech Stack

* LangGraph
* LangChain
* OpenAI GPT-4o-mini
* Pydantic
* Python
* dotenv

---

## 📂 Project Structure

```text
project/
│
├── main.py
├── .env
├── requirements.txt
└── README.md
```

---

## 📊 Sample Output

```python
{
    "language_feedback": "...",
    "analysis_feedback": "...",
    "clarity_feedback": "...",
    "overall_feedback": "...",
    "individual_scores": [8, 7, 9],
    "avg_score": 8.0
}
```

---

## 🎯 Key Concepts Demonstrated

* Multi-Agent Systems
* LangGraph State Management
* Structured Output with Pydantic
* Parallel Agent Execution
* LLM-as-a-Judge
* Workflow Orchestration
* Agent Collaboration

---

## 🔮 Future Improvements

* UPSC-specific rubric evaluation
* Fact-checking agent
* Grammar correction agent
* Citation quality evaluation
* Essay rewriting suggestions
* PDF report generation
* Human-in-the-loop review

---

## 📜 License

This project is open-source and available under the MIT License.
