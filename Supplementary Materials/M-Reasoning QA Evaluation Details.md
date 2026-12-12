# M-Reasoning QA Evaluation Details

CallbackBench evaluates the callback understanding capabilities of large language models (LLMs) across two dimensions: Callback Perception (CP) and Callback Reasoning (CR). M-Reasoning QA is an open-ended task that requires models to generate natural-language explanations of the semantic relationship between the setup and the callback, as well as the underlying humor mechanism.

Since the same callback may be explained in different yet valid ways, we follow the semantic evaluation approach of [PunchBench (Ouyang et al., 2025)](https://aclanthology.org/2025.acl-long.49/), focusing on the consistency of the core meaning between model responses and human reference answers.

## 1. Evaluation Framework

For M-Reasoning QA, we employ Qwen3.5-27B as the evaluator to determine whether a model-generated explanation correctly captures the callback relationship and its underlying humor mechanism by comparing it with the human reference answer.

```mermaid
flowchart TD
    A[Model Response] --> C[Semantic Evaluator: Qwen3.5-27B]
    B[Human Reference] --> C
    C --> D[Correct: 1]
    C --> E[Incorrect: 0]
    D --> F[Evaluation Score]
    E --> F
```

The evaluation focuses on the substantive meaning of the explanation rather than its specific wording, sentence structure, or length. The final evaluation score is calculated as the proportion of correctly answered instances among all evaluated instances.

## 2. Evaluation Criteria

The following criteria describe the core considerations for semantic evaluation in M-Reasoning QA.

| Evaluation Criterion | Description |
| --- | --- |
| Contextual Consistency | Whether the explanation is consistent with the information conveyed in the original context. |
| Relational Correctness | Whether the explanation correctly captures the semantic relationship between the setup and the callback. |
| Humor Understanding | Whether the explanation accurately describes how this relationship generates or enhances humor. |
| Semantic Consistency | Whether the explanation preserves the core meaning of the human reference answer. |

These criteria inform the overall correctness judgment rather than serving as separately quantified scoring dimensions.

For open-ended explanations, model responses are not required to reproduce the human reference answer verbatim. Different natural-language formulations are acceptable when they accurately convey the essential callback relationship and its underlying humor mechanism.

## 3. Evaluation Prompt

The evaluation prompt is organized around the task description, human reference answer, model response, and semantic judgment instructions. The following illustrative template describes the core evaluation logic of M-Reasoning QA.

```text
You are an evaluator assessing callback understanding.

Task:
Determine whether the model-generated explanation correctly captures
the relationship between the setup and the callback and its underlying
humor mechanism.

Human Reference Answer:
{reference_answer}

Model Response:
{model_response}

Evaluation Instructions:
1. Determine whether the response correctly captures the core semantic
   relationship of the callback.
2. Determine whether the response correctly explains how this
   relationship generates humor.
3. Allow different wording and formulations; exact textual matching
   is not required.
4. Judge the correctness of the response based on its semantic
   consistency with the core meaning of the human reference answer.

Output:
Correct or Incorrect
```

This evaluation approach converts open-ended natural-language responses into correctness judgments, allowing different formulations to be assessed against a common evaluation objective.

## 4. Evaluator Selection and Discussion

### 4.1 LLM-as-a-Judge

Using LLMs to evaluate open-ended responses is an established approach in LLM benchmarking. For example, MT-Bench (Zheng et al., 2023) employs LLM-based evaluation for open-ended, multi-turn dialogue responses, while WildBench (Lin et al., 2025) incorporates task-specific evaluation criteria into the automated assessment of model-generated responses.

CallbackBench applies this evaluation approach to context-dependent humor understanding. Human annotations provide a reference for semantic judgments, with the evaluation focusing on the model's understanding of the callback relationship and its humor mechanism.

### 4.2 Separation of Inference and Evaluation

In CallbackBench, Qwen3.5-27B serves both as an evaluated model and as a semantic evaluator. These two roles have distinct objectives, and model inference and semantic evaluation are conducted as separate processes.

| Model Role | Description |
| --- | --- |
| Evaluated Model | Generates a callback explanation based on the task instruction and provided input. |
| Evaluator | Assesses the semantic correctness of a generated explanation against the human reference answer. |

Similar overlapping model roles can be found in related evaluation frameworks such as MT-Bench and WildBench.

CallbackBench focuses on reference-based correctness judgments rather than subjective preference comparisons between model responses. The central evaluation objective is to determine whether the generated explanation accurately conveys the callback relationship and its underlying humor mechanism.

### 4.3 Potential Evaluator Bias

Prior research has identified potential biases in LLM-based evaluation, including verbosity bias and self-enhancement bias (Zheng et al., 2023).

In CallbackBench, human reference answers provide a semantic basis for evaluation. The evaluation focuses on the core meaning of model-generated explanations rather than their linguistic form.

Nevertheless, reference-based evaluation and the separation of inference and scoring do not eliminate potential evaluator bias. Further comparison with human judgments and alternative evaluators would help assess the reliability of open-ended callback reasoning evaluation more comprehensively.

## References

- Ouyang, K., et al. (2025). **PunchBench: Benchmarking MLLMs in Multimodal Punchline Comprehension.** Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), 986–1008. [Paper](https://aclanthology.org/2025.acl-long.49/)
- Zheng, L., et al. (2023). **Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena.** Advances in Neural Information Processing Systems, 36, 46595–46623. [Paper](https://arxiv.org/abs/2306.05685)
- Lin, B. Y., et al. (2025). **WildBench: Benchmarking LLMs with Challenging Tasks from Real Users in the Wild.** International Conference on Learning Representations (ICLR). [Paper](https://arxiv.org/abs/2406.04770)
