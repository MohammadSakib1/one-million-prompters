# Experiment 4: Data Analysis Prompting

## Objective

To explore how clear instructions and structured data can help an AI assistant perform basic data analysis and communicate findings.

## 1. Scenario

A small educational institution wants to understand the performance of six students based on their examination scores.

## 2. Dataset

| Student   | Mathematics | Programming | Database |
| --------- | ----------: | ----------: | -------: |
| Student A |          85 |          90 |       82 |
| Student B |          72 |          78 |       75 |
| Student C |          90 |          88 |       94 |
| Student D |          65 |          70 |       68 |
| Student E |          88 |          92 |       89 |
| Student F |          76 |          81 |       79 |

## 3. Analysis Prompt

**Prompt:**

> Act as a data analyst. Analyze the following student examination dataset.
>
> Calculate:
>
> 1. Each student's average score.
> 2. The average score for each subject.
> 3. The highest-performing student based on overall average.
> 4. The highest-performing subject based on class average.
> 5. Any noticeable patterns in the results.
>
> Present the student averages and subject averages in separate Markdown tables.
>
> Finish with a concise summary of the findings. Show your calculations where appropriate and do not invent missing data.

## 4. Prompt Design Analysis

| Element             | Purpose                                           |
| ------------------- | ------------------------------------------------- |
| Role                | Establishes a data analyst perspective.           |
| Context             | Defines an educational performance analysis task. |
| Input               | Supplies a complete sample dataset.               |
| Instructions        | Specifies the calculations required.              |
| Output format       | Requests separate Markdown tables.                |
| Accuracy constraint | Prohibits inventing missing information.          |

## 5. Key Learning

Data analysis prompting is useful when working with structured information.

A well-designed prompt should clearly identify:

- The dataset.
- The required calculations.
- The expected output.
- Any assumptions or accuracy requirements.

AI-generated calculations should always be checked, especially when used for important decisions.

## 6. Skills Demonstrated

- Data-oriented prompting
- Structured input preparation
- Analytical task specification
- Table generation
- Accuracy-focused instructions

## Note

The dataset is fictional and created for this learning example. This document describes a proposed prompting exercise, not a verified analysis performed on real student records.
