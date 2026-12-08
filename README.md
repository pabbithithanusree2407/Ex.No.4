# Ex.No.4-EXP 4 Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.•	Few-shot Prompting - Chain of Thought -	Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting
### DATE: 7/12/26                                                                      
### REGISTER NUMBER : 212224050028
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


## 3. Introduction

Prompt Engineering is the process of designing effective instructions to obtain accurate and useful responses from Artificial Intelligence (AI) models.

Different prompting techniques help AI understand tasks, solve problems and generate better outputs.

In this experiment, seven prompting techniques are implemented using a Smart Irrigation System as an engineering case study.

## 4. Engineering Case Study: Smart Irrigation System

### Problem Statement

Traditional irrigation systems often supply water without considering the actual moisture level of the soil. This may result in unnecessary water consumption.

A Smart Irrigation System is designed to monitor soil moisture automatically and control the water pump based on the moisture level.

### Components Required

| Component | Purpose |
|---|---|
| Soil Moisture Sensor | Measures soil moisture level |
| Microcontroller | Processes sensor information |
| Relay Module | Controls the water pump |
| Water Pump | Supplies water to plants |
| Power Supply | Provides electrical power |

### Working Principle

1. The soil moisture sensor measures the moisture level of the soil.
2. The sensor sends the readings to the microcontroller.
3. The microcontroller compares the reading with a predefined threshold.
4. If the soil is dry, the water pump is switched ON.
5. If sufficient moisture is detected, the water pump is switched OFF.
6. The process repeats continuously.

**Example Control Conditions:**
- Soil moisture below 40%: Turn ON the pump.
- Soil moisture at or above 40%: Turn OFF the pump.

*Note: The 40% threshold is an illustrative value and should be calibrated according to soil type and plant requirements.*

## 5. Implementation of Prompting Techniques

### 5.1 Zero-shot Prompting

**Definition:** Zero-shot prompting means asking an AI model to perform a task without providing any examples.

**Prompt:**

```text
Explain how a Smart Irrigation System works.
Describe how soil moisture sensors detect water
levels and how a microcontroller automatically
controls a water pump based on soil moisture.

Also explain its advantages and applications.
```

**Sample Output:**

A Smart Irrigation System automatically monitors soil moisture and controls water supply to plants.

The soil moisture sensor measures the moisture level and sends the data to the microcontroller. The microcontroller compares the reading with a predefined threshold.

If the soil is dry, the water pump is switched ON. If the soil has sufficient moisture, the pump is switched OFF.

This system helps conserve water, reduces manual work and improves irrigation efficiency.

**Observation:** The AI generated a basic explanation without requiring examples.

---

### 5.2 Few-shot Prompting

**Definition:** Few-shot prompting provides a few examples to the AI before asking it to solve a new problem.

**Prompt:**

```text
Example 1:
Soil Moisture = 20%
Condition = Dry
Action = Turn ON the water pump.

Example 2:
Soil Moisture = 80%
Condition = Wet
Action = Turn OFF the water pump.

Example 3:
Soil Moisture = 35%
Condition = Dry
Action = Turn ON the water pump.

Now consider:

Soil Moisture = 60%

Identify the soil condition and suggest the
appropriate pump action based on the examples.
```

**Sample Output:**

Soil Moisture = 60%

Condition = Sufficient Moisture

Action = Turn OFF the water pump.

**Observation:** The AI followed the given examples and applied the same decision pattern to the new input.

---

### 5.3 Chain of Thought Prompting

**Definition:** Chain of Thought prompting encourages an AI model to provide a structured, step-by-step explanation of a problem and its solution.

**Prompt:**

```text
Analyze the working of a Smart Irrigation System.

Explain the solution in the following steps:

1. Read the soil moisture sensor value.
2. Compare the reading with the threshold value.
3. Determine whether irrigation is required.
4. Decide the water pump operation.
5. Explain how the system saves water.

Provide a clear step-by-step explanation.
```

**Sample Output:**

Step 1: The soil moisture sensor measures the moisture level of the soil.

Step 2: The microcontroller receives the sensor reading and compares it with the threshold value.

Step 3: If the moisture level is below 40%, the soil is considered dry.

Step 4: The microcontroller activates the relay to switch ON the water pump.

Step 5: When sufficient moisture is detected, the pump is switched OFF.

Step 6: Continuous monitoring helps prevent unnecessary water usage.

**Observation:** The AI provided a structured explanation of the system's operation and decision-making process.

---

### 5.4 Persona Pattern

**Definition:** Persona prompting assigns a specific role to the AI to generate responses from a particular professional perspective.

**Prompt:**

```text
Act as an Agricultural Automation Engineer.

Design a Smart Irrigation System using a soil
moisture sensor, microcontroller, relay module
and water pump.

Explain the working principle, components,
control logic, advantages and applications
of the system.
```

**Sample Output:**

As an Agricultural Automation Engineer, I recommend designing a sensor-based irrigation system.

The system consists of:

1. Soil Moisture Sensor – Detects soil moisture.
2. Microcontroller – Processes sensor readings.
3. Relay Module – Controls pump operation.
4. Water Pump – Supplies water to the plants.
5. Power Supply – Provides electrical energy.

The microcontroller continuously monitors the soil moisture level and operates the pump automatically.

**Advantages:**
- Reduces water wastage.
- Minimizes manual irrigation.
- Improves water management.
- Supports efficient agricultural practices.

**Observation:** The AI generated an engineering-oriented response with technical details and practical recommendations.

---

### 5.5 Reverse Prompting

**Definition:** Reverse prompting starts with a problem or desired outcome and asks the AI to identify the questions, requirements or information needed to develop a suitable solution.

**Prompt:**

```text
I want to develop a Smart Irrigation System.

Before providing the final design, identify the
important technical questions and requirements
that must be considered.

Include questions about:

1. Soil moisture requirements.
2. Sensor selection.
3. Water pump capacity.
4. Microcontroller selection.
5. Power supply.
6. Irrigation area.

After identifying the requirements, suggest
a basic system design using reasonable assumptions.
```

**Sample Output:**

The following requirements should be considered before developing the system:

1. What type of soil is used?
2. What moisture level is required for the plants?
3. Which soil moisture sensor is suitable?
4. What pump capacity is required?
5. Which microcontroller will be used?
6. What power supply is required?

**Suggested Design:**

A basic Smart Irrigation System can use a soil moisture sensor connected to an Arduino or another microcontroller. The controller processes the sensor readings and operates a water pump through a suitable relay module.

**Observation:** The AI identified important design requirements before suggesting a solution.

---

### 5.6 Graph Prompting

**Definition:** Graph prompting represents information or a problem using connected nodes, relationships, flowcharts or graph structures.

**Prompt:**

```text
Create a flowchart representing a Smart Irrigation
System.

Include the following steps:

1. Start.
2. Read soil moisture.
3. Compare moisture with threshold.
4. Check whether the soil is dry.
5. If YES, turn ON the water pump.
6. If NO, turn OFF the water pump.
7. Repeat the monitoring process.

Represent the system using connected nodes
and decision branches.
```

**Sample Output:**

```mermaid
flowchart TD
    A([Start]) --> B[Read Soil Moisture]
    B --> C{Moisture Below 40%?}
    C -->|Yes| D[Turn ON Water Pump]
    C -->|No| E[Turn OFF Water Pump]
    D --> F[Monitor Soil Again]
    E --> F
    F --> B
```

**Observation:** The AI represented the irrigation process using a flowchart, making the system operation easier to understand.

---

### 5.7 Active Prompting

**Definition:** Active prompting involves identifying missing information and asking relevant questions to improve the quality of the final AI response.

**Prompt:**

```text
Help me design a Smart Irrigation System.

First, identify the missing technical information
required for the design.

Ask me questions about:

1. Soil type.
2. Required moisture threshold.
3. Water pump capacity.
4. Microcontroller selection.
5. Power supply.
6. Irrigation area.

After receiving my answers, prepare an
improved engineering design.

If information is unavailable, clearly mention
the assumptions used.
```

**Sample Output:**

Before designing the system, the following questions should be answered:

1. What type of soil will be used?
2. What moisture level is suitable for the plants?
3. What is the required water pump capacity?
4. Which microcontroller will be used?
5. What power supply is available?
6. How large is the irrigation area?

After receiving the information, the system design can be improved according to the actual requirements.

**Observation:** The AI identified missing information and requested additional inputs before preparing the final design.

---

## 6. Evaluation Criteria

The seven prompting techniques are evaluated using the following criteria.

### A. Reasoning

Measures how logically and clearly the AI explains the engineering problem and its solution.

### B. Correctness

Measures the technical accuracy of the generated response, including sensor operation, control logic and engineering information.

### C. Token Usage

Measures the number of tokens used by the prompt and generated response.

Lower token usage indicates a more concise response, provided that the answer is sufficiently accurate and complete.

## 7. Comparison Table

The following table is used to compare all seven prompting techniques.

| Prompting Technique | Reasoning (1–5) | Correctness (1–5) | Token Usage |
|---|---|---|---|
| Zero-shot | To be evaluated | To be evaluated | To be measured |
| Few-shot | To be evaluated | To be evaluated | To be measured |
| Chain of Thought | To be evaluated | To be evaluated | To be measured |
| Persona Pattern | To be evaluated | To be evaluated | To be measured |
| Reverse Prompting | To be evaluated | To be evaluated | To be measured |
| Graph Prompting | To be evaluated | To be evaluated | To be measured |
| Active Prompting | To be evaluated | To be evaluated | To be measured |

### Evaluation Scale

| Score | Performance |
|---|---|
| 1 | Poor |
| 2 | Below Average |
| 3 | Average |
| 4 | Good |
| 5 | Excellent |

## 8. Result Analysis

The different prompting techniques demonstrate different ways of interacting with AI models.

- Zero-shot prompting generates direct answers without examples.
- Few-shot prompting uses examples to guide the AI.
- Chain of Thought provides structured explanations.
- Persona prompting generates responses from a specified professional perspective.
- Reverse prompting identifies requirements before suggesting a solution.
- Graph prompting represents the engineering process visually.
- Active prompting identifies missing information and improves the final design through interaction.

The evaluation scores and token counts will help identify which technique provides the most suitable balance between reasoning, correctness and efficiency.

## 9. Advantages of Prompting Techniques

1. Improves communication with AI models.
2. Helps solve engineering problems systematically.
3. Generates structured and understandable responses.
4. Supports technical decision-making.
5. Helps visualize engineering systems.
6. Reduces ambiguity in problem descriptions.
7. Improves the quality of AI-generated solutions.

## 10. Conclusion

In this experiment, seven different AI prompting techniques were implemented using a Smart Irrigation System as an engineering case study.

The techniques were used to generate explanations, solve problems, identify technical requirements and represent the system using a flowchart.

Their performance is evaluated based on Reasoning, Correctness and Token Usage.

This experiment demonstrates how different prompting techniques can improve communication with AI models and support engineering problem-solving and system design.

## 11. Applications

- Smart Agriculture.
- Automatic Irrigation Systems.
- Water Management.
- Agricultural Automation.
- IoT-Based Monitoring Systems.
- Precision Farming.

---



# Result: The various types of Prompts are executed successfully with generated the report.
