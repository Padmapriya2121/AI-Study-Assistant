# AI-2: Prompt Engineering

**Internship:** Valentius Kryptix  
**Task:** AI-2 – Prompt Engineering  
**Model Used:** Google Gemini (Model 6, as displayed in Google AI Studio)  
**Tool:** Google AI Studio

## 1. Introduction

The objective of this task was to explore three important prompt engineering techniques: Zero-shot prompting, Few-shot prompting, and Chain-of-Thought prompting.

The task also involved testing structured JSON output generation across multiple inputs.

All experiments were performed using Google AI Studio to understand how different prompting techniques influence the accuracy, consistency, and structure of Large Language Model (LLM) responses.

## 2. Experiment 1 – Zero-shot vs Few-shot Prompting

### Objective

To compare sentiment classification using zero-shot prompting and few-shot prompting.

### Task

Classify five customer reviews into Positive, Negative, or Neutral categories.

### A. Zero-shot Prompting

**Prompt:**

Classify the sentiment of each customer review as Positive, Negative, or Neutral.

Return only the review number and its sentiment. Do not provide explanations.

Reviews:
1. The product quality is excellent and delivery was fast.
2. The package arrived late and the product was damaged.
3. The product is okay, nothing special.
4. I absolutely love this purchase!
5. The customer service was terrible and unhelpful.

**Actual Gemini Output:**

1. Positive
2. Negative
3. Neutral
4. Positive
5. Negative

**Observation:**

Gemini correctly classified all five reviews without receiving any examples. This established the baseline result for comparison.

### B. Few-shot Prompting

**Prompt:**

You are a sentiment classification assistant. Classify each customer review as Positive, Negative, or Neutral.

Follow these examples:

Example 1:  
Review: "The food was delicious and the service was excellent."  
Sentiment: Positive

Example 2:  
Review: "The delivery was very late and the item was broken."  
Sentiment: Negative

Example 3:  
Review: "The product is average and meets basic expectations."  
Sentiment: Neutral

Example 4:  
Review: "I am extremely happy with my purchase!"  
Sentiment: Positive

Now classify these reviews:

1. The product quality is excellent and delivery was fast.
2. The package arrived late and the product was damaged.
3. The product is okay, nothing special.
4. I absolutely love this purchase!
5. The customer service was terrible and unhelpful.

Return only the review number and its sentiment. Do not provide explanations.

**Actual Gemini Output:**

1. Positive
2. Negative
3. Neutral
4. Positive
5. Negative

### Comparison

| Metric | Zero-shot | Few-shot |
|---|---:|---:|
| Examples provided | 0 | 4 |
| Reviews tested | 5 | 5 |
| Correct classifications | 5 | 5 |
| Accuracy | 100% | 100% |

### Analysis

Both techniques produced identical and correct results. Zero-shot prompting performed well without examples, while few-shot prompting provided additional guidance through labelled examples. In this experiment, few-shot prompting did not improve accuracy, but it demonstrated how examples can guide the expected output format and classification behaviour.

## 3. Experiment 2 – Chain-of-Thought Prompting

### Objective

To compare a direct prompt with a step-by-step prompting approach for solving a multi-step mathematical problem.

### Problem

A shopkeeper buys 3 notebooks for ₹40 each and 2 pens for ₹15 each. He sells all the items for ₹180. Calculate his total cost price, profit, and profit percentage.

### A. Direct Prompting

**Prompt:**

A shopkeeper buys 3 notebooks for ₹40 each and 2 pens for ₹15 each. He sells all the items for ₹180. Calculate his total cost price, profit, and profit percentage.

Give only the final answers without showing calculations.

**Actual Gemini Output:**

Total Cost Price: ₹150  
Profit: ₹30  
Profit Percentage: 20%

### B. Chain-of-Thought Prompting

**Prompt:**

Solve the following problem carefully. Break the solution into clear steps and show the calculations for each step.

A shopkeeper buys 3 notebooks for ₹40 each and 2 pens for ₹15 each. He sells all the items for ₹180. Calculate his total cost price, profit, and profit percentage.

Present the final answers clearly.

**Actual Gemini Output:**

Here is the step-by-step solution to the problem:

**Step 1: Calculate the Total Cost Price (CP)**

Cost of 3 notebooks:

Cost of notebooks = 3 × ₹40 = ₹120

Cost of 2 pens:

Cost of pens = 2 × ₹15 = ₹30

Total Cost Price (CP):

Total CP = ₹120 + ₹30 = ₹150

**Step 2: Calculate the Profit**

Total Selling Price (SP) = ₹180

Since the Selling Price (₹180) is greater than the Cost Price (₹150), the shopkeeper makes a profit.

Profit = Selling Price − Cost Price

Profit = ₹180 − ₹150 = ₹30

**Step 3: Calculate the Profit Percentage**

Profit Percentage Formula:

Profit Percentage = (Profit / Total Cost Price) × 100

Calculation:

Profit Percentage = (30 / 150) × 100 = 1/5 × 100 = 20%

**Final Answers:**

Total Cost Price: ₹150  
Profit: ₹30  
Profit Percentage: 20%

### Comparison

| Metric | Direct Prompt | Step-by-step Prompt |
|---|---|---|
| Cost price | ₹150 | ₹150 |
| Profit | ₹30 | ₹30 |
| Profit percentage | 20% | 20% |
| Calculations shown | No | Yes |
| Final answer | Correct | Correct |

### Analysis

Both prompts generated the correct final answer. The direct prompt returned only the final values, whereas the step-by-step prompt showed the calculations in a clear sequence. This made the result easier to understand and verify. However, the final answer accuracy did not change between the two approaches.

## 4. Experiment 3 – Structured JSON Output

### Objective

To test whether Gemini can consistently extract specific information from text and return it in a predefined JSON structure.

### Required JSON Structure

```json
{
  "name": "string",
  "date": "string",
  "amount": "string"
}
```

### Prompt Used

You are an information extraction assistant.

Extract the following information from the given text:

- name
- date
- amount

Return the result strictly in valid JSON using this exact structure:

```json
{
  "name": "string",
  "date": "string",
  "amount": "string"
}
```

Rules:

1. Do not add explanations or Markdown formatting.
2. Use "Not provided" if any field is missing.
3. Preserve the date and amount as mentioned in the text.
4. Return only one valid JSON object.

### Test 1 – All Fields Present

**Input:**

Priya purchased a laptop on 15 November 2026 for ₹55,000.

**Actual Gemini Output:**

```json
{
  "name": "Priya",
  "date": "15 November 2026",
  "amount": "₹55,000"
}
```

### Test 2 – All Fields Present

**Input:**

Rahul paid ₹12,500 on 20 October 2026 for a training course.

**Actual Gemini Output:**

```json
{
  "name": "Rahul",
  "date": "20 October 2026",
  "amount": "₹12,500"
}
```

### Test 3 – Missing Amount

**Input:**

Ananya registered for a workshop on 5 December 2026.

**Actual Gemini Output:**

```json
{
  "name": "Ananya",
  "date": "5 December 2026",
  "amount": "Not provided"
}
```

### Test 4 – Missing Date

**Input:**

Arjun purchased a mobile phone for ₹18,999.

**Actual Gemini Output:**

```json
{
  "name": "Arjun",
  "date": "Not provided",
  "amount": "₹18,999"
}
```

### Test 5 – Missing Name

**Input:**

A customer paid ₹7,500 on 12 November 2026 for an online course.

**Actual Gemini Output:**

```json
{
  "name": "Not provided",
  "date": "12 November 2026",
  "amount": "₹7,500"
}
```

### Results

| Test | Expected Result | Status |
|---|---|---|
| Test 1 | All fields extracted | Pass |
| Test 2 | All fields extracted | Pass |
| Test 3 | Missing amount identified | Pass |
| Test 4 | Missing date identified | Pass |
| Test 5 | Missing name identified | Pass |

**Observed extraction success rate: 5/5 test cases (100%).**

Note: Extraction success and JSON syntax validity are separate measurements. JSON syntax should be validated independently before claiming a 100% JSON-validity rate.

### Analysis

The explicit JSON structure and clear instructions helped Gemini return consistent field names and values. The instruction to use "Not provided" handled missing information effectively. All five test cases produced the expected extracted values.

## 5. Overall Conclusion

Through these experiments, I explored three important prompt engineering techniques: Zero-shot prompting, Few-shot prompting, and Chain-of-Thought prompting. I also tested structured JSON output generation using five different input cases.

The experiments helped me understand how examples, clear instructions, step-by-step explanations, and predefined output formats influence the responses generated by Large Language Models.

Zero-shot and few-shot prompting produced the same classification accuracy in the selected task. Chain-of-Thought prompting made the mathematical solution easier to understand and verify. Structured output prompting successfully extracted the required information across all five test cases.

Overall, this task provided practical experience in designing effective prompts, comparing model outputs, testing structured responses, and understanding the importance of reliable LLM behaviour.