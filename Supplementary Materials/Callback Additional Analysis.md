# Callback Additional Analysis

To further understand the performance of large language models (LLMs) on CallbackBench, we provide supplementary analyses from three perspectives: prompting strategies, contextual understanding, and potential error patterns. These analyses discuss factors that may influence Callback Perception and Callback Reasoning, as well as the challenges associated with context-dependent humor understanding.

## 1. Impact of Prompting Strategies

As shown in Table 1 of the paper, the performance of LLMs on callback understanding varies across inference settings.

**Three-shot Prompting.** By providing demonstrations in the same language and QA format as the target instance, Three-shot prompting helps models understand the task requirements, the essential characteristics of callbacks, and the expected response format. The overall experimental results indicate that most evaluated models achieve some improvement when demonstrations are provided. However, the benefits of demonstrations vary across models and tasks, and performance improvements are not consistent in all settings.

**Chain-of-Thought Prompting.** CoT employs task-specific, step-by-step guidance to help models understand the essential characteristics of callbacks, analyze the task requirements, and reason over the given context. The experimental results show that CoT improves performance for some models and tasks, although its benefits are task-dependent. For tasks requiring accurate identification of relevant contextual information, additional reasoning steps do not necessarily lead to better performance.

Overall, the effectiveness of prompting strategies depends on both model capabilities and task characteristics. Effectively integrating contextual perception with reasoning guidance remains an important direction for improving callback understanding.

## 2. Contextual Understanding Analysis

### 2.1 Callback Perception and Reasoning

Callback understanding requires models not only to identify humorous expressions but also to establish semantic connections between an earlier setup and a subsequent callback.

The experimental results reveal differences in model performance between Callback Perception (CP) and Callback Reasoning (CR). Models generally perform relatively well on tasks that provide candidate answers or explicitly specify relevant contextual information, whereas tasks requiring independent identification of relevant sentences and contextual relationships remain more challenging.

These observations highlight the importance of identifying and utilizing relevant contextual information in callback understanding.

### 2.2 Task Complexity and Openness

The different QA formats in CallbackBench assess callback understanding from complementary perspectives.

| QA Group | Primary Capability Requirements |
| --- | --- |
| Continuation QA | Understanding the relationship between a continuation and its preceding context |
| Relation QA | Identifying or explaining the relationship between the setup and the callback |
| N+1 QA | Understanding a specified target sentence in relation to its preceding context |
| M-Sentences / M-Reasoning QA | Performing open-ended localization or explanation within a complete context |

The overall experimental results suggest that tasks requiring more independent identification of relevant information and more open-ended responses tend to present greater challenges for models.

In particular, M-Sentences QA requires models to locate the callback within a complete context rather than evaluate a specified target sentence or select from predefined candidate answers. This task places greater demands on the ability to identify relevant contextual information and establish semantic connections across sentences.

## 3. Error Analysis

A defining characteristic of callback humor is its dependence on earlier contextual information. Based on the task formulations of CallbackBench and the linguistic characteristics of callbacks, we outline the following potential error patterns to illustrate the challenges that models may encounter in callback understanding.

### 3.1 False-positive Detection

Lexical repetition, topic continuation, and semantic relatedness do not necessarily constitute a callback. Models may place excessive emphasis on surface-level similarities between earlier and later expressions while overlooking whether their connection creates or enhances humor. This may lead to the incorrect identification of non-callback expressions as callbacks.

### 3.2 Missed Detection

Callbacks do not always involve explicit lexical repetition. They may also be realized through semantic extension or reinterpretation of earlier information. When the setup and callback lack obvious surface-level linguistic correspondence, models need to recognize their implicit semantic connections. Excessive reliance on explicit linguistic cues may cause models to overlook such callbacks.

### 3.3 Contextual Localization Errors

Within a multi-sentence context, models may identify locally humorous expressions but fail to accurately locate the callback sentence associated with the earlier setup.

This potential error highlights the distinction between local humor recognition and cross-sentence callback localization, as well as the complexity of identifying relevant information in an open-ended context.

### 3.4 Relation Misclassification

Different callback types may exhibit similar linguistic characteristics. For example, reinterpretation of earlier information may also involve lexical repetition. Consequently, relying solely on surface-level linguistic features may lead models to overlook the primary semantic relationship between the setup and the callback.

### 3.5 Insufficient Humor Reasoning

Identifying the relationship between a setup and a callback does not necessarily entail a sufficient explanation of its humor mechanism. Models may describe lexical repetition or semantic connections between earlier and later expressions without explaining how the later expression exploits earlier information to create humor.

This potential error illustrates the distinction between recognizing semantic relationships and achieving a deeper understanding of humor mechanisms.

### 3.6 Illustrative Example

Consider the representative example presented in Fig. 2 of the paper:

| Sentence | Content |
| --- | --- |
| Setup | My boss said, “Treat this office like your home.” |
| Intermediate Context | Yesterday, he caught me taking a nap. |
| Callback | I said, “You told me to feel at home.” |

The humorous effect arises from the reinterpretation of an earlier expression: the callback turns the boss's metaphorical instruction about the workplace into a justification for taking a nap in the office.

Understanding this callback involves three key aspects: identifying the connection between the earlier and later expressions, recognizing how the meaning of the earlier expression is reinterpreted in the new context, and explaining how this reinterpretation creates humor.

Merely identifying the recurrence of the word *home* is insufficient to fully explain the humor mechanism of this callback.

Overall, callback understanding involves multiple complementary capabilities, including surface-level linguistic recognition, cross-sentence semantic association, and reasoning about humor mechanisms. Strengthening the coordination among these capabilities may contribute to improving LLMs' understanding of context-dependent humor.
