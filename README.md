# PURE-MMQA: Multimodal Question Answering for Requirements Engineering

PURE-MMQA is a multimodal question-answering benchmark for Software Requirements Specifications (SRS). It is designed to support research on Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), and multimodal document understanding in Requirements Engineering (RE).

The benchmark contains **795 question–answer pairs** derived from **10 SRS documents** in the PURE requirements dataset. It includes questions grounded in textual requirements as well as multimodal questions generated using document text and visual material, such as diagrams, figures, and other embedded images.

## Repository Contents

| File | Description |
| --- | --- |
| [PURE_MMQA.csv](PURE_MMQA.csv) | The benchmark dataset, including questions, answers, modalities, task labels, and source evidence references. |
| [M2XRAG_QA_Generation.ipynb](M2XRAG_QA_Generation.ipynb) | Jupyter/Google Colab notebook containing the QA generation, LLM-based evaluation, semantic deduplication, and analysis workflow. |

## Dataset Overview

| Modality | QA pairs | Percentage |
| --- | ---: | ---: |
| Text-only | 483 | 60.75% |
| Multimodal | 312 | 39.25% |
| **Total** | **795** | **100%** |

### Requirements Engineering Tasks

Questions are organized into four RE task categories.

| Task | Description | Text-only | Multimodal | Total |
| --- | --- | ---: | ---: | ---: |
| DIS — Requirements Discovery | Discovering requirements, locating information, and identifying stakeholders. | 162 | 114 | 276 |
| EXE — Requirements Execution | Understanding workflows, system behavior, interactions, and process logic. | 137 | 105 | 242 |
| GOV — Requirements Governance | Examining business rules, policies, constraints, and risks. | 92 | 51 | 143 |
| EVL — Requirements Evaluation | Examining requirement quality, metrics, and evaluation criteria. | 92 | 42 | 134 |
| **Total** | | **483** | **312** | **795** |

### Additional Dataset Characteristics

| Characteristic | Distribution |
| --- | --- |
| Evidence type | Explicit: 542; Implicit: 253 |
| Voted difficulty | Easy: 672; Medium: 18; Hard: 105 |
| Question generation model family | Claude: 278; Gemini: 260; GPT: 257 |

## Dataset Schema

| Column | Description |
| --- | --- |
| `Question_ID` | Unique identifier for a QA item. |
| `Task` | Requirements Engineering task category: DIS, EXE, GOV, or EVL. |
| `model` | LLM family used to generate the item. |
| `pdf_file` | Filename of the source SRS document. |
| `Question` | Natural-language question. |
| `modality` | Generation modality: `text_only` or `multimodal`. |
| `Voted_difficulty` | Voted difficulty label: Easy, Medium, or Hard. |
| `voted_difficulty_score` | Recorded numerical difficulty score from the evaluation workflow. |
| `evidence_type` | Whether the evidence is labeled Explicit or Implicit. |
| `images_used` | List of image paths provided during multimodal generation, where applicable. |
| `context` | Source context supplied for question and answer generation, where available. |
| `direct_answer` | Initial direct answer produced by the generator. |
| `generated_answer` | Expanded answer produced by the generator. |
| `Final_Answer` | Final reference answer for the benchmark item. |
| `Page` | Annotated source page reference(s). |
| `Section` | Annotated source section reference(s). |

**Evidence interpretation:** `images_used` records images provided during generation; it does not necessarily identify only the images needed to answer a question. Use the annotated page and section references to locate supporting evidence in the original SRS documents. Check whether printed page numbers correspond to PDF file-page indices before evaluating page retrieval. Use the categorical difficulty label when analyzing difficulty: the released numerical column is not consistently aligned with that label.

## Dataset Construction

The generation notebook implements the following workflow:

1. **Document preparation:** Extract textual content and visual material from SRS documents.
2. **Task definition and prompt design:** Define the RE task categories and construct separate text-only and multimodal prompts.
3. **QA generation:** Generate structured questions and answers using GPT, Gemini, and Claude.
4. **Automated evaluation:** Assess question and answer quality using multiple LLM judges and rubric-based criteria, including clarity, relevance, answerability, correctness, and faithfulness.
5. **Semantic deduplication:** Identify candidate duplicate questions with cross-encoder similarity scoring and prepare requests for multi-LLM verification.
6. **Quality analysis:** Analyze evaluator agreement, difficulty, similarity decisions, and other diagnostic measures.

The released CSV provides the final benchmark records. The notebook documents the automated construction workflow, rather than a fully self-contained reproduction of the final curated CSV.

## Getting Started

### Load the Dataset

Install pandas if needed:

```bash
pip install pandas
```

Load the dataset and retain only valid QA records:

```python
import pandas as pd

df = pd.read_csv("PURE_MMQA.csv")

tasks = ["DIS", "EXE", "GOV", "EVL"]
df = df.loc[df["Task"].isin(tasks)].copy()
df = df.reset_index(drop=True)

assert len(df) == 795
assert df["Question_ID"].is_unique

print(df[["Question", "Final_Answer", "modality"]].head())
print(df["modality"].value_counts())
```

The task filter is necessary for the current CSV export because it also contains trailing summary/non-QA rows. The dataset statistics in this README refer only to the 795 valid QA records.

### Select a Modality

```python
text_only = df[df["modality"] == "text_only"]
multimodal = df[df["modality"] == "multimodal"]
```

### Run the QA Generation Notebook

1. Open [M2XRAG_QA_Generation.ipynb](M2XRAG_QA_Generation.ipynb) in Google Colab.
2. Follow the notebook's runtime dependency installation and restart instructions.
3. Mount Google Drive and obtain the source PDF documents and visual assets.
4. Review and adapt the data paths, model configurations, and API credentials for your environment.
5. Execute the required sections in order, using saved intermediate outputs where applicable.

**Important:** Do not select **Run all**. Some cells restart the runtime, use large models, submit paid API requests, and write intermediate outputs to Google Drive. Store API keys securely rather than committing credentials.

Full reproduction requires access to the original SRS files, visual assets, appropriate model/API access, intermediate files or regenerated equivalents, and the trained cross-encoder checkpoint used for deduplication. The final SIM-J multi-judge execution is handled in a separate notebook, `SIMJ_Three_Judge_V2.ipynb`, referenced by the generation notebook but not included in this two-file repository. The final curation and any subsequent annotation changes are not completely reproduced by the provided notebook alone.

## Research Applications

PURE-MMQA can be used to investigate:

- Text-only and multimodal RAG for requirements document question answering.
- Retrieval of relevant SRS pages, sections, and visual evidence.
- The effectiveness of LLMs and vision-language models across different RE tasks.
- Performance differences between text-only and multimodal questions.
- Evidence-grounded answer generation and evaluation against reference answers.

When evaluating retrieval, use the question as the retrieval input and reserve reference answers, annotated pages and sections, and evidence metadata for evaluation rather than supplying them to the retriever. The CSV contains image references, not image pixel data; experiments using visual evidence require the corresponding source assets.

## Citation and Licensing

If you use PURE-MMQA in your research, please acknowledge the benchmark and cite its accompanying research paper once the official bibliographic information is available.

The dataset is derived from the PURE requirements dataset. Refer to the original source documents and their applicable usage terms. A separate license for this repository has not been specified in the files currently provided.
