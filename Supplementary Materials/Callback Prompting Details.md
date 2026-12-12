# Callback Prompting Details

To evaluate the callback understanding capabilities of large language models (LLMs) under different inference settings, CallbackBench evaluates three prompting settings: **Zero-shot**, **Three-shot (3-shot)**, and **Chain-of-Thought (CoT)** prompting.

Three-shot prompting is a specific form of few-shot in-context learning, in which three demonstrations are provided in the input prompt [1]. CoT prompting elicits intermediate reasoning before the final answer [2, 3]. The two settings examine complementary aspects of callback understanding: learning from demonstrations and reasoning with explicit guidance.

| Prompting Setting | Key Prompt Component | Evaluation Objective |
| :--- | :--- | :--- |
| Zero-shot | Task instruction without demonstrations | Assess baseline callback understanding. |
| Three-shot | Three input–output demonstrations | Examine the effect of in-context demonstrations. |
| CoT | Guidance for intermediate reasoning | Examine the effect of explicit reasoning guidance. |

The templates below illustrate the prompting strategies using N+1 QA. The examples are constructed for documentation purposes rather than reproduced from the original evaluation inputs. Text enclosed in curly braces denotes a placeholder for the target instance.

## 1. Three-shot Prompting

Few-shot prompting [1] provides input–output demonstrations within the context of a language model, without requiring updates to model parameters. Three-shot prompting uses exactly three demonstrations to illustrate the task and the expected response format.

For callback understanding, demonstrations can illustrate the distinction between a later utterance that humorously recalls earlier information and one that merely continues the narrative.

### 1.1 Prompt Structure

The illustrative three-shot template contains four components:

| Component | Description |
| :--- | :--- |
| **Task Instruction** | Defines callback and specifies the requirements of the current QA task. |
| **Demonstrations** | Provides three examples, each containing an input, a question, and its corresponding answer. |
| **Target Instance** | Presents the context and question to be evaluated without revealing the reference answer. |
| **Output Instruction** | Specifies the expected answer format for the current task. |

```text
Task Instruction
       |
       v
Demonstrations
  - Example 1: Input + Question + Answer
  - Example 2: Input + Question + Answer
  - Example 3: Input + Question + Answer
       |
       v
Target Instance
       |
       v
Output Instruction
```

### 1.2 Illustrative Prompt Template

The following example illustrates the three-shot prompt structure using **N+1 QA**, which requires the model to determine whether a target sentence forms a callback with the preceding context.

```text
Task Instruction:
A callback is a context-dependent humor mechanism in which a later
utterance recalls, extends, or reinterprets earlier information to
create or enhance a humorous effect.
Determine whether the target sentence forms a callback with the
preceding context.

Example 1:
Context: My roommate treats the refrigerator like a museum. Every time
he opens it, he just stands there admiring what's inside.
Target Sentence: Yesterday, he spent ten minutes visiting the cheese exhibit.
Question: Does the target sentence form a callback with the preceding context?
Answer: Yes

Example 2:
Context: I went to the supermarket yesterday and bought some fruit.
Target Sentence: This morning, I ate an apple.
Question: Does the target sentence form a callback with the preceding context?
Answer: No

Example 3:
Context: My dad calls our treadmill the most expensive clothes rack in the house.
Target Sentence: When he announced he was finally going to exercise, I asked
whether he planned to take the shirts off his fitness equipment.
Question: Does the target sentence form a callback with the preceding context?
Answer: Yes

Target Instance:
Context: {context}
Target Sentence: {target_sentence}
Question: Does the target sentence form a callback with the preceding context?

Output Instruction:
Please answer Yes or No.

Answer:
```

## 2. Chain-of-Thought (CoT) Prompting

Wei et al. (2022) [2] introduced CoT prompting using demonstrations that include intermediate reasoning steps. Kojima et al. (2022) [3] subsequently proposed zero-shot CoT, which elicits step-by-step reasoning through an explicit instruction without requiring demonstrations. The illustrative template below follows the latter instruction-based formulation.

Given the context-dependent nature of callbacks, CoT prompting is intended to encourage models to examine earlier contextual information, later utterances, and their semantic relationships, and to determine how these relationships create or enhance humor.

### 2.1 Prompt Structure

The illustrative CoT template contains four components:

| Component | Description |
| :--- | :--- |
| **Task Instruction** | Defines callback and specifies the requirements of the current QA task. |
| **Target Instance** | Presents the context and question to be evaluated. |
| **Reasoning Instruction** | Encourages the model to reason step by step before producing its final answer. |
| **Output Instruction** | Specifies the expected format of the reasoning and final answer. |

```text
Task Instruction
       |
       v
Target Instance
       |
       v
Reasoning Instruction
       |
       v
Output Instruction
```

### 2.2 Illustrative Prompt Template

Using **N+1 QA** as an example, the following template illustrates how an explicit reasoning instruction can be incorporated into the prompt.

```text
Task Instruction:
A callback is a context-dependent humor mechanism in which a later
utterance recalls, extends, or reinterprets earlier information to
create or enhance a humorous effect.
Determine whether the target sentence forms a callback with the
preceding context.

Target Instance:
Context: {context}
Target Sentence: {target_sentence}
Question: Does the target sentence form a callback with the preceding context?

Reasoning Instruction:
Let's think step by step. Provide your final answer after completing
your reasoning.

Output Format:
Reasoning: [Step-by-step reasoning]
Final Answer: [Yes / No]
```

---

**References**

[1] Brown, T. B., et al. (2020). Language Models are Few-Shot Learners. *Advances in Neural Information Processing Systems (NeurIPS)*, 33, 1877–1901. [Paper](https://proceedings.neurips.cc/paper/2020/hash/1457c0d6bfcb4967418bfb8ac142f64a-Abstract.html).

[2] Wei, J., et al. (2022). Chain-of-Thought Prompting Elicits Reasoning in Large Language Models. *Advances in Neural Information Processing Systems (NeurIPS)*, 35, 24824–24837. [Paper](https://proceedings.neurips.cc/paper_files/paper/2022/hash/9d5609613524ecf4f15af0f7b31abca4-Abstract.html).

[3] Kojima, T., et al. (2022). Large Language Models are Zero-Shot Reasoners. *Advances in Neural Information Processing Systems (NeurIPS)*, 35, 22199–22213. [Paper](https://proceedings.neurips.cc/paper/2022/hash/8bb0d291acd4acf06ef112099c16f326-Abstract-Conference.html).
