# Advanced Prompt Engineering Examples

This document contains practical examples of structured prompt engineering techniques developed for independent learning and experimentation.

Each example includes a complete prompt with realistic input so it can be tested directly using an AI chatbot.

## 1. Role-Based Prompting

**Objective:** Assign a specific role to guide the AI's response.

**Prompt:**

> Act as a senior Python developer with experience in software engineering and code optimization.
>
> Review the following Python function:
>
> ```python
> def find_duplicates(numbers):
>     duplicates = []
>     for i in range(len(numbers)):
>         for j in range(i + 1, len(numbers)):
>             if numbers[i] == numbers[j] and numbers[i] not in duplicates:
>                 duplicates.append(numbers[i])
>     return duplicates
>
> values = [4, 2, 7, 4, 9, 2, 5, 7, 7]
> print(find_duplicates(values))
> ```
>
> Complete these tasks:
>
> 1. Explain how the function works.
> 2. Identify its time complexity.
> 3. Identify potential inefficiencies.
> 4. Provide an optimized implementation.
> 5. Explain why the new implementation is more efficient.
>
> Keep the explanation suitable for an intermediate Python developer.

**Technique:** Role definition, task decomposition, and technical context.

**Expected learning:** A clearly defined role and task can help guide the AI toward a more relevant technical explanation.

---

## 2. Context-Based Prompting

**Objective:** Provide background information to make the response relevant to a specific situation.

**Prompt:**

> I recently completed a Bachelor's degree in Computer Science and Engineering.
>
> My current technical skills include:
>
> - Python and C++
> - Machine Learning and Computer Vision
> - TensorFlow and Scikit-learn
> - Git and GitHub
> - Basic software development
>
> My career goal is to transition toward AI/ML engineering while strengthening my general software engineering foundation.
>
> Create a structured 30-day learning plan.
>
> Requirements:
>
> 1. Divide the plan into four weekly milestones.
> 2. Include practical programming exercises.
> 3. Recommend two portfolio projects.
> 4. Include measurable weekly goals.
> 5. Keep the plan realistic for someone learning independently.
>
> Present the result as a Markdown table followed by a short explanation.

**Technique:** Background context, constraints, and goal-oriented instructions.

**Expected learning:** Relevant background information helps an AI system tailor its response to a particular task.

---

## 3. Structured Output Prompting

**Objective:** Control how generated information is organized and presented.

**Prompt:**

> Compare Python, Java, and C++ for backend software development.
>
> Evaluate them using the following criteria:
>
> - Performance
> - Learning difficulty
> - Memory management
> - Development speed
> - Ecosystem
> - Common backend applications
>
> Present your response using a Markdown table with these columns:
>
> | Language | Performance | Learning Curve | Memory Management | Common Applications |
>
> After the table:
>
> 1. Identify the major strengths of each language.
> 2. Explain their main limitations.
> 3. Recommend which language a beginner should learn first and explain why.
>
> Use concise explanations and avoid unsupported claims.

**Technique:** Output formatting, explicit requirements, and structured instructions.

**Expected learning:** Defining the desired output format makes responses easier to read and compare.

---

## 4. Iterative Prompt Improvement

**Objective:** Improve the quality and usefulness of an AI response by refining the original prompt.

### Initial Prompt

> Explain machine learning.

### Improved Prompt

> Explain machine learning to a second-year Computer Science student.
>
> Cover:
>
> 1. What machine learning is.
> 2. How it differs from traditional programming.
> 3. Supervised, unsupervised, and reinforcement learning.
> 4. Two real-world applications for each category.
>
> Use simple language and practical examples.

### Further Refined Prompt

> Create a structured study guide about machine learning for a second-year Computer Science student.
>
> Include:
>
> - A clear definition.
> - A comparison between traditional programming and machine learning.
> - Explanations of supervised, unsupervised, and reinforcement learning.
> - A comparison table.
> - Two practical applications for each learning category.
> - Five revision questions with answers.
>
> Organize the response using headings and tables.

**Technique:** Iterative refinement and progressive specification.

**Expected learning:** Adding context, scope, and formatting requirements can make a broad prompt more useful.

---

## 5. Data Analysis Prompting

**Objective:** Guide an AI system through a structured analysis of a small dataset.

**Sample Dataset:**

| Student | Python | Mathematics | Database |
| ------- | -----: | ----------: | -------: |
| A       |     85 |          78 |       90 |
| B       |     72 |          88 |       75 |
| C       |     90 |          92 |       89 |
| D       |     65 |          70 |       68 |
| E       |     88 |          84 |       95 |
| F       |     76 |          80 |       72 |

**Prompt:**

> Act as a data analyst.
>
> Analyze the following student performance dataset:
>
> | Student | Python | Mathematics | Database |
> | ------- | -----: | ----------: | -------: |
> | A       |     85 |          78 |       90 |
> | B       |     72 |          88 |       75 |
> | C       |     90 |          92 |       89 |
> | D       |     65 |          70 |       68 |
> | E       |     88 |          84 |       95 |
> | F       |     76 |          80 |       72 |
>
> Perform the following tasks:
>
> 1. Calculate the average score for each subject.
> 2. Identify the highest-performing student by overall average.
> 3. Identify the highest and lowest individual subject scores.
> 4. Compare performance across the three subjects.
> 5. Recommend two suitable visualizations.
>
> Show the calculations where appropriate. Use only the supplied data and do not invent additional observations.

**Technique:** Task decomposition, data grounding, and analytical instructions.

**Expected learning:** Breaking a complex analytical task into smaller steps makes the requested output easier to evaluate.

---

## 6. Document Summarization with Constraints

**Objective:** Extract important information from a document while preserving its original meaning.

**Sample Document:**

> GreenTech Solutions conducted a quarterly review of its software development operations.
>
> During the quarter, the company completed 12 software development tasks out of 15 planned tasks. The development team reported that delays were mainly caused by integration issues and changing project requirements.
>
> The company introduced weekly progress meetings to improve coordination. It also plans to provide additional technical training to developers during the next quarter.
>
> The management team identified improved communication and more consistent project documentation as priorities for the upcoming period.

**Prompt:**

> Summarize the following business report.
>
> Your tasks:
>
> 1. Identify the main objective of the report.
> 2. Extract the key numerical information.
> 3. Identify the challenges reported.
> 4. Summarize the actions already introduced.
> 5. Identify the planned improvements.
>
> Constraints:
>
> - Preserve all important numerical information.
> - Do not introduce facts absent from the document.
> - Separate completed actions from future plans.
> - Use concise bullet points.
>
> Document:
>
> [Use the GreenTech Solutions report above.]

**Technique:** Contextual summarization, information extraction, and explicit constraints.

**Expected learning:** Clear summarization instructions help preserve important distinctions in source material.

---

## 7. Responsible AI Usage and Source Grounding

**Objective:** Encourage evidence-based responses and reduce unsupported claims.

**Sample Source:**

> Project Alpha began in January 2026. The development team consists of five members. The project is currently in its testing phase. The project manager has not announced a release date.

**Prompt:**

> Answer the following questions using only the supplied source.
>
> Questions:
>
> 1. When did Project Alpha begin?
> 2. How many team members are involved?
> 3. What is the current project phase?
> 4. When will the project be released?
>
> Source:
>
> Project Alpha began in January 2026. The development team consists of five members. The project is currently in its testing phase. The project manager has not announced a release date.
>
> Instructions:
>
> - Use only information supported by the source.
> - If the source does not contain an answer, explicitly say so.
> - Do not guess or fabricate information.
> - Keep each answer separate and concise.

**Technique:** Source-grounded prompting, uncertainty handling, and factual constraints.

**Expected learning:** AI-generated responses should be checked against the available evidence.

---

## Key Takeaways

These examples demonstrate several useful prompt engineering techniques:

- Role definition
- Context provision
- Task decomposition
- Structured output
- Iterative refinement
- Data-grounded analysis
- Document summarization
- Responsible AI usage

**Note:** These are independently prepared practice examples based on concepts covered in the One Million Prompters curriculum. They are not presented as official course assignments or verified experimental results.
