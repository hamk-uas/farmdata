<!-- Translation sync: this file is up to date with the Finnish source 2026/Harjoituskysymykset.md as of commit ff30439126b33c908e73da956313111013953094. To catch up, translate the changes shown by: git diff ff30439126b33c908e73da956313111013953094 HEAD -- 2026/Harjoituskysymykset.md (then update the commit hash here). -->
# Practice Questions for the Exam – Basics of Programming and Using AI

These multiple-choice questions help you practice for the course exam and test whether you have understood the fundamentals of programming and using AI. The goal is not to memorize Python commands by heart, but to understand how program code works and how to use AI effectively and responsibly to assist with programming.

Think of your own answer to each question first, and then click **Show correct answer and explanation** to check it.

---

## Question 1

```python
farm = "Koivula"
cows = 45
avg_yield = 32.5
```

**Which of the following in the code above is a string?**

- a. `cows`
- b. `"Koivula"`
- c. `32.5`

<details>
<summary>Show correct answer and explanation</summary>

**Correct answer: b.**

Text enclosed in quotation marks, `"Koivula"`, is a string. On the left side of the equals sign, `farm`, `cows`, and `avg_yield` are variables; `45` is an integer, and `32.5` is a floating-point (decimal) number.

</details>

---

## Question 2

**Alongside regular AI chats, autonomous AI agents that develop programs have emerged. What is the key difference between a coding AI agent and a traditional text-only AI chat?**

- a. An AI agent can create source code files, run code, test how the program works, and fix errors it discovers on its own, whereas a plain chat only produces code suggestions for the user to copy and run.
- b. You always have to write ready-made Python code for an AI agent, whereas you can write natural language to an AI chat.
- c. An AI agent works without programming languages, and the analysis it produces cannot be inspected in code.

<details>
<summary>Show correct answer and explanation</summary>

**Correct answer: a.**

A traditional AI chat produces text and code snippets in a conversation that the user copies and runs manually. An AI agent can also operate more autonomously inside a development environment: it creates and edits source files, executes the program, inspects outputs or error messages, and fixes bugs based on them.

</details>

---

## Question 3

```python
area = 8
# 210 kg of seed are needed per hectare
seed_rate_ha = 210
print("Seed needed:", area * seed_rate_ha, "kg")
```

**What does the code above print?**

- a. `Seed needed: 210 kg per hectare`
- b. `Seed needed: area * seed_rate_ha kg`
- c. `Seed needed: 1680 kg`

<details>
<summary>Show correct answer and explanation</summary>

**Correct answer: c.**

A line starting with `#` is a comment, which Python neither executes nor prints. Inside the `print` function, text in quotation marks is printed as-is, while the multiplication outside quotation marks (`area * seed_rate_ha`) is evaluated using the variables' values (`8 * 210 = 1680`).

</details>

---

## Question 4

```python
temperature = 6
temperature = 14
temperature = temperature - 4
print(temperature)
```

**What does the code above print?**

- a. `10`
- b. `6`
- c. `16`

<details>
<summary>Show correct answer and explanation</summary>

**Correct answer: a.**

Python executes code line by line from top to bottom, and a variable always holds the value most recently assigned to it. On the second line, the old value `6` is replaced by `14`, and on the third line a new value `14 - 4 = 10` is calculated from the previous value and stored back in the same variable.

</details>

---

## Question 5

**You received confidential production and financial data from a partner farm that must not be disclosed to outsiders. However, you would like to use a public AI service to help write Python code. How should you proceed?**

- a. You can freely upload the entire confidential dataset to any free AI service, because AI services do not store or process data submitted by users.
- b. You cannot use Python at all to analyze confidential data.
- c. First verify that you have permission and check the AI service's terms of use and privacy policy, or ask the AI for code using only column names and fabricated example data without sending the confidential data itself.

<details>
<summary>Show correct answer and explanation</summary>

**Correct answer: c.**

Confidential or private data must not be sent to an AI service without first verifying permission as well as the service's terms of use and privacy policy. To write Python code, an AI usually does not need the real dataset at all: it is enough to describe the goal, table structure, and column names, or provide a few rows of made-up sample data.

</details>

---

## Question 6

```python
total_rain = rain_mon + rain_tue
rain_mon = 5
rain_tue = 3
print(total_rain)
```

**What happens when the code above is executed in a new, empty Python Notebook?**

- a. The program prints `8`, because the rainfall values for both days are in the same code cell.
- b. The program stops with an error message, because the variables `rain_mon` and `rain_tue` are used before values have been assigned to them.
- c. The program prints `0`, because the variables do not yet have values on the first line.

<details>
<summary>Show correct answer and explanation</summary>

**Correct answer: b.**

The Python interpreter reads and executes code line by line from top to bottom. On the first line, the variables `rain_mon` and `rain_tue` do not exist yet, so execution halts immediately with an error (`NameError`). Variables must be assigned values before they are used in calculations.

</details>

---

## Question 7

**You run a code cell in Google Colab and get an error message. Your free quota for Colab's built-in Gemini is used up, so you open another AI chat (such as ChatGPT or Claude) in a separate browser tab. What should you do so that the external AI can best help you fix the error?**

- a. Simply write to the AI: *"My Python code does not work in Colab, fix the error."*
- b. Clear the entire notebook and ask the AI to rewrite the program from scratch without telling it about your data.
- c. Copy the code you ran, the full error message as-is, and the relevant details about your data (such as variable names and table column names) to the AI.

<details>
<summary>Show correct answer and explanation</summary>

**Correct answer: c.**

An external AI service cannot automatically see your Google Colab notebook. You should therefore provide context: your code, variable and column names, and the complete error message verbatim — the error message gives the AI directly actionable information about the cause of the error and the line where it occurred.

</details>

---

## Question 8

```python
temperature = 3

if temperature < 0:
    print("Freezing")
elif temperature <= 5:
    print("Cool")
else:
    print("Warm")

print("Check complete")
```

**What does the code above print?**

- a. `Cool` followed on the next line by `Check complete`
- b. Only `Cool`
- c. `Cool`, `Warm`, and `Check complete`

<details>
<summary>Show correct answer and explanation</summary>

**Correct answer: a.**

The conditions of an `if`/`elif`/`else` statement are evaluated in order from top to bottom, and only the indented block of the first condition that holds (`temperature <= 5`) is executed. The final `else` block is skipped. The last line `print("Check complete")` is not indented, so it is outside the conditional statement and always executes.

</details>

---

## Question 9

**You ask an AI to calculate the average July temperature from Finnish weather data. The Python code generated by the AI runs without any error messages and prints `-42.8 °C`. What can you conclude and how should you proceed?**

- a. Because Python did not raise an error message, the calculation and result must be correct.
- b. Even though the code ran technically without errors, the result is not sensible: you must inspect the source data and the AI-generated code (for example, for erroneous readings or missing values), and you can ask the AI to explain what the code does.
- c. Python cannot handle negative and positive decimal numbers in the same column.

<details>
<summary>Show correct answer and explanation</summary>

**Correct answer: b.**

Error-free execution only means that Python was able to run the instructions — it does not guarantee that the result is substantively correct. For instance, erroneous sensor readings in the data, the wrong column, or an assumption made by the AI can distort the result. You should always evaluate whether a result makes sense and ask the AI to explain the code step by step whenever anything is unclear.

</details>

---

## Question 10

```python
temperature = 18
wind = 7

if temperature > 10 and wind < 5:
    print("Suitable spraying weather")
else:
    print("Do not spray")
```

**What does the code above print and why?**

- a. `Suitable spraying weather`, because the temperature is over 10 degrees.
- b. Both messages, because one condition is true and the other is false.
- c. `Do not spray`, because with `and` both conditions must be true, and wind is not below 5.

<details>
<summary>Show correct answer and explanation</summary>

**Correct answer: c.**

When conditions are combined with `and`, the combined condition is true only when both conditions hold at the same time. Although `temperature > 10` is true, `wind < 5` is false (`7` is not less than `5`), so the program executes the `else` branch.

</details>
