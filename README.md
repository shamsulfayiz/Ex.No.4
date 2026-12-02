# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE: 02/12/2026                                                                           
### REGISTER NUMBER : 212225060257
### Aim: To write the prompt for the following prompt types and compare that with different AI tools and evaluate that using any one evaluation method (Ex. Rubrics). Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting 

### Explanation - Any one use case from Unit 5 and write the prompt for that with the unit 2 Prompt types given above.

Procedure:
1.	Define the Scenario and Use Case:
Scenario:
The manufacturing industry is looking to reduce manual monitoring and increase efficiency through automation. The system will utilize IoT devices and embedded controllers to automate equipment, monitor performance, and enable predictive maintenance. The goal is to streamline the production process, minimize downtime, and enhance energy efficiency.
Target Audience:
Manufacturing companies, specifically in sectors like automotive, electronics, and food processing, where automation can significantly improve productivity.

Main Objectives:

•	Improve production efficiency by 30%.
•	Minimize machinery downtime with predictive maintenance.
•	Enable real-time monitoring and remote control of manufacturing systems.
•	Reduce energy consumption by optimizing processes.
 
2.	Identify Prompt Patterns for Each Design Aspect:
Idea Generation Prompts:

Comparative Analysis Prompt
Definition: Asking for a comparison between two or more concepts, often highlighting similarities and differences.
•	"Compare and contrast deep learning and machine learning."
•	"How do renewable and non-renewable energy sources differ?"

Experiential Perspective Prompt:
> 	“As a software engineer, what are the benefits of using cloud computing in your projects?”
>  “From a student’s perspective, describe the challenges of online learning.”

Everyday Functioning Prompts:
*	  “Describe the role of machine learning in everyday apps like YouTube or Netflix."
*	 	“How is encryption used in daily life when sending WhatsApp messages?”

Universal Prompt Structures:
^ 	“Explain [concept] in simple terms with an example.”
^  “Explain the process of [task] step by step.”

Prompt Size Limitations:
&  	“Translate this 5000-word essay into Tamil.”
→ Manageable chunks: “Translate the first 1000 words into Tamil, then continue.”
&  “Give me 50 examples of AI applications.”
→ Adjust for size: “Give me 10 AI applications at a time.”

# Prompt Engineering Techniques on Engineering Case Studies

## Objective

Implement 7 prompting techniques on 3 engineering case studies, then evaluate each on **Reasoning**, **Correctness** and **Token usage**.

| Item | Details |
|---|---|
| Techniques | Zero-shot, Few-shot, Chain of Thought, Persona, Reverse, Graph, Active |
| Case studies | Smart Irrigation, Drone Navigation, Robot Path Planning |
| Metrics | Reasoning (1-5), Correctness (0/1), Token usage (measured) |
| Runs | 7 techniques x 3 cases = 21 runs (repeat 3 times and average) |

---

## 1. Case Studies and Ground Truth

### Case A: Smart Irrigation
**Task:** A tomato plot is 100 m². Soil moisture is 28%. The irrigation threshold is 35%. Rain probability is 20%. Rule: irrigate if moisture is below the threshold AND rain probability is below 50%. The plot needs 4 mm of water. The pump delivers 20 L/min. Decide whether to irrigate and for how long.

**Ground truth:** Irrigate. 4 mm x 100 m² = 400 L. 400 / 20 = **20 minutes**.

### Case B: Drone Navigation
**Task:** A drone flies A -> B (1200 m), B -> C (900 m), then C -> A (1500 m). Its speed is 10 m/s. There is a headwind on leg A -> B only, which reduces ground speed to 8 m/s. The battery lasts 12 min, and 20% must stay in reserve. Is the mission feasible?

**Ground truth:** Time = 150 + 90 + 150 = 390 s = 6.5 min. Usable battery = 9.6 min. **Feasible**, with a 3.1 min margin.

### Case C: Robot Path Planning
**Task:** A 5x5 grid uses (x, y) coordinates. Start is (0,0) and goal is (4,4). Obstacles are (1,0), (1,1), (1,2), (3,2), (3,3), (3,4). The robot moves up, down, left or right, one cell per step. Find the shortest path.

**Ground truth:** **12 steps**. One valid path is (0,0) -> (0,1) -> (0,2) -> (0,3) -> (1,3) -> (2,3) -> (2,2) -> (2,1) -> (3,1) -> (4,1) -> (4,2) -> (4,3) -> (4,4).

---

## 2. Prompt Templates

`{TASK}` is replaced with the task text of Case A, B or C. The examples below use Case A.

### 2.1 Zero-shot
```text
{TASK}
Give the final answer.
```

### 2.2 Few-shot
```text
Solve the problem. Follow the format of the examples.

Example 1:
Problem: A 50 m² field needs 2 mm of water. The pump delivers 10 L/min. How long should it run?
Answer: 2 mm x 50 m² = 100 L. 100 / 10 = 10 min.

Example 2:
Problem: A 200 m² field needs 3 mm of water. The pump delivers 30 L/min. How long should it run?
Answer: 3 mm x 200 m² = 600 L. 600 / 30 = 20 min.

Problem: {TASK}
Answer:
```

### 2.3 Chain of Thought (CoT)
```text
{TASK}
Let's think step by step. Show each step of your reasoning, then state the final answer on a new line starting with "Final answer:".
```

### 2.4 Persona Pattern
```text
Act as a senior agricultural engineer with 15 years of experience in precision irrigation. 
Explain your decision the way you would brief a farmer.
{TASK}
```
For Case B use a "UAV flight-control engineer". For Case C use a "robotics motion-planning engineer".

### 2.5 Reverse Prompting
Two stages. Stage 1 asks the model to design the prompt from a desired output. Stage 2 runs that prompt.
```text
STAGE 1
Here is the ideal output I want:
"Decision: Irrigate. Water needed = 400 L. Runtime = 20 min. Reason: moisture 28% < 35% and rain probability 20% < 50%."

Write the best prompt that would make an LLM produce this kind of output for any irrigation problem. List any information you would need to ask me before answering.

STAGE 2
Use the prompt you wrote in Stage 1 on this problem: {TASK}
```
Count tokens for **both stages** together.

### 2.6 Graph Prompting
```text
Model this problem as a graph before solving it.
1. List the nodes (states, locations or conditions).
2. List the edges with their weights (cost, distance, time or rule).
3. Find the answer by traversing the graph.
4. State the final answer.

{TASK}
```
Case A nodes: Moisture check -> Rain check -> Compute volume -> Compute time. Case B nodes: A, B, C with time-weighted edges. Case C nodes: the free grid cells.

### 2.7 Active Prompting
This technique selects the most uncertain questions and has a human annotate them as exemplars.
```text
STEP 1  Prepare 8 similar questions per case (vary the numbers).
STEP 2  Ask each question 5 times with temperature > 0.
STEP 3  Compute uncertainty = number of unique answers / 5.
STEP 4  Pick the 2 questions with the highest uncertainty.
STEP 5  Write the correct step-by-step solution for those 2 by hand.
STEP 6  Use them as the exemplars:

Example 1 (uncertain): {Q1} -> {hand-written reasoning and answer}
Example 2 (uncertain): {Q2} -> {hand-written reasoning and answer}
Problem: {TASK}
Answer:
```
Count tokens for the final prompt in Step 6. Report the Step 2 sampling cost separately.

---

## 3. Evaluation Method

### 3.1 Metrics

| Metric | How to measure | Scale |
|---|---|---|
| Correctness | Does the final answer match the ground truth? | 1 = correct, 0 = wrong |
| Reasoning | Are the steps logical, complete and free of unsupported jumps? | 1-5 rubric below |
| Token usage | Input tokens + output tokens, measured with the script in Section 5 | Integer count |

### 3.2 Reasoning rubric

| Score | Meaning |
|---|---|
| 1 | No reasoning shown |
| 2 | Reasoning is shown but mostly wrong |
| 3 | Partly correct, with missing steps |
| 4 | Correct, with minor gaps |
| 5 | Fully correct, complete and well justified |

### 3.3 Efficiency (optional)
```text
Efficiency = Correctness / Total tokens x 1000
```

---



## 4. Token Counting Script

```python
# pip install tiktoken
import tiktoken

enc = tiktoken.get_encoding("cl100k_base")

def count_tokens(text: str) -> int:
    return len(enc.encode(text))

prompt = "Paste the prompt here"
response = "Paste the model response here"

inp, out = count_tokens(prompt), count_tokens(response)
print(f"Input: {inp} | Output: {out} | Total: {inp + out}")
```

If you use an API, you can instead read the `usage` field of the response.

---

## 5. Hypotheses to Test

These are expectations to check against your data. They are not results.

- Zero-shot should use the fewest tokens, but it may fail on multi-step cases (B and C).
- CoT and Graph should improve reasoning scores on Cases B and C, at the cost of more output tokens.
- Few-shot and Active should add input tokens through their exemplars, but they should make the output format consistent.
- Persona should change tone and explanation style more than correctness.
- Reverse should have the highest overhead because it needs two stages.

## 6. Conclusion (write after the experiment)

- Best accuracy: 
- Best reasoning: 
- Most token-efficient: 
- Recommended technique per case: 

## Repository Structure

```text
.
├── README.md
├── prompts/
│   ├── case_a_irrigation.md
│   ├── case_b_drone.md
│   └── case_c_robot.md
├── results/
│   └── results.csv
└── token_counter.py
```



# Result: The various types of Prompts are executed successfully with generated the report.
