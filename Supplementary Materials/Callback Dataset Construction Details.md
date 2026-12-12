# Callback Dataset Construction Details

Callback-1K is a bilingual Chinese–English dataset for context-dependent humor understanding, comprising 1,000 manually annotated and reviewed stand-up comedy transcript samples. Dataset construction involves data collection, human annotation, and quality checking. Based on the resulting annotations, different QA formats are constructed to evaluate Callback Perception and Callback Reasoning.

## 1. Data Collection

### 1.1. Data Sources

The source materials for Callback-1K are primarily collected from StandUp4AI (Barriere et al., 2025) [1] and publicly available online stand-up comedy transcript resources.

| Data Source | Description |
| --- | --- |
| StandUp4AI | A multilingual dataset containing stand-up comedy transcripts and audience laughter annotations, providing source materials for callback sample selection. |
| Publicly Available Stand-up Comedy Resources | Publicly available online stand-up comedy transcript resources that supplement the collection of Chinese and English samples. |

Unlike general humor detection, callback understanding emphasizes the contextual relationship between an earlier setup and a later callback. Data collection therefore focuses on transcript segments with complete context and coherent semantic structures.

### 1.2. Data Selection

Given the cross-sentence nature of callbacks, data selection focuses on the following criteria:

| Selection Criterion | Description |
| --- | --- |
| Contextual Completeness | The transcript segment contains sufficient contextual information to support callback identification. |
| Semantic Coherence | The sentences form a relatively coherent semantic structure. |
| Transcription Quality | Severe transcription errors and missing text that impede semantic understanding are avoided. |
| Domain Relevance | The source material is relevant to stand-up comedy and the requirements of callback understanding tasks. |

Samples with substantial textual omissions, incomplete context, or unclear contextual relationships are excluded during selection. Human annotation is then conducted to determine whether each sample contains a callback and to record the corresponding contextual locations and explanatory information where applicable.

### 1.3. Dataset Composition

Following data selection, human annotation, and quality checking, Callback-1K contains 1,000 samples, distributed as follows:

| Language | Callback-positive | Callback-negative | Total |
| --- | ---: | ---: | ---: |
| Chinese | 260 | 240 | 500 |
| English | 270 | 230 | 500 |
| **Total** | **530** | **470** | **1,000** |

The dataset covers different forms of callback relations, including recalling, extending, and reinterpreting earlier information. Callback-negative samples are included to evaluate whether models can distinguish ordinary contextual connections from callback-based humor.

## 2. Data Deduplication

Stand-up comedians may reuse identical or similar humorous material across different performances. Consequently, transcripts from the same comedian may contain overlapping content.

During the construction of Callback-1K, manual deduplication is performed to reduce the potential influence of repeated material on dataset composition and evaluation results.

Specifically, the collected transcripts are grouped by comedian, and the contents of relevant transcript segments from the same comedian are manually compared. Redundant segments containing duplicate content are removed, while distinct segments from the same comedian may be retained as separate samples.

```mermaid
flowchart TD
    A[Collected Transcripts] --> B[Grouping by Comedian]
    B --> C[Manual Content Comparison]
    C --> D[Duplicate Content]
    C --> E[Distinct Content]
    D --> F[Remove Redundant Segments]
    E --> G[Retain Distinct Segments]
```

This procedure focuses on content redundancy rather than restricting the number of samples contributed by each comedian. Manual content comparison reduces repeated occurrences of the same humorous material within the dataset.

## 3. Distractor Construction

CallbackBench adopts different QA formats to evaluate callback identification, relation recognition, and understanding of humor mechanisms.

Drawing on the QA construction approach of related humor understanding benchmarks such as PunchBench (Ouyang et al., 2025) [2], distractors are designed according to the evaluation objectives of the corresponding tasks.

The distractors primarily consist of the following three types:

| Distractor Type | Description |
| --- | --- |
| Non-Callback Continuations | Candidate continuations that do not form the target callback relation with the given preceding context. |
| Incorrect Relation Labels | Candidate labels that do not describe the primary relation between the setup and the callback. |
| Incorrect Explanations | Candidate explanations that do not correctly describe the callback relation or its underlying humor mechanism. |

### 3.1. Non-Callback Continuations

In Continuation Matching QA, the model is required to select the continuation that forms a callback with the preceding context from multiple candidate continuations.

The corresponding distractors consist of candidate continuations that do not form the target callback relation. Such continuations may be contextually relevant without generating the corresponding humorous callback effect through the reuse of earlier information.

This task primarily evaluates whether models can distinguish ordinary contextual continuations from humorous callbacks.

### 3.2. Incorrect Relation Labels

In Relation Matching QA, the model is required to identify the primary relation between the setup and the callback based on the complete context.

Distractors consist of candidate labels that do not describe the primary relation of the given callback. Since different callback relations may share similar surface-level linguistic features, identifying the correct relation requires understanding the underlying semantic connection rather than relying solely on lexical repetition or local semantic similarity.

### 3.3. Incorrect Explanations

In the relevant Callback Reasoning tasks, models are required to identify or verify natural-language descriptions that correctly explain the callback relation and its underlying humor mechanism.

The corresponding distractors consist of incorrect candidate explanations. Examples include explanations that mischaracterize the relation between earlier and later sentences, misinterpret contextual information, or fail to correctly explain how the humorous effect arises.

These tasks primarily evaluate whether models can understand the core semantics and humor mechanisms of callbacks beyond identifying relevant linguistic information.

### 3.4. Illustrative Example

The representative example in Figure 2 of the paper illustrates the design of different types of distractors.

| Sentence | Content |
| --- | --- |
| Setup | My boss said, “Treat this office like your home.” |
| Intermediate Context | Yesterday, he caught me taking a nap. |
| Callback | I said, “You told me to feel at home.” |

In this example, the later expression humorously reinterprets the boss's metaphor about the workplace as a justification for taking a nap in the office.

Different types of distractors are illustrated below:

| Distractor Type | Illustrative Distractor |
| --- | --- |
| Non-Callback Continuation | I apologized and went back to work. |
| Incorrect Relation Label | Extension |
| Incorrect Explanation | It is a literal statement about office behavior. |

These examples illustrate the distinct evaluation objectives of continuation matching, relation recognition, and humor mechanism explanation.

Overall, distractor construction is intended to assess models' understanding of contextual relations and humor mechanisms, emphasizing the underlying semantic connection between the setup and the callback rather than surface-level linguistic relevance alone.

## References

[1] Barriere, V., Gomez, N., Hemamou, L., Callejas, S., & Ravenet, B. (2025). **StandUp4AI: A New Multilingual Dataset for Humor Detection in Stand-up Comedy Videos.** [Paper](https://arxiv.org/abs/2505.18903).

[2] Ouyang, K., Liu, Y., Li, S., Liu, Y., Zhou, H., Meng, F., Zhou, J., & Sun, X. (2025). **PunchBench: Benchmarking MLLMs in Multimodal Punchline Comprehension.** Proceedings of the 63rd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers), 986–1008. [Paper](https://aclanthology.org/2025.acl-long.49/).
