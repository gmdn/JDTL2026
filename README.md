# Exploratory Pilot Replication Materials

Supplementary materials for the paper *Towards Evaluation Criteria for LLM-Assisted Definition Generation along the Human–AI Continuum*, submitted to the Journal of Digital Terminology and Lexicography (JDTL).

This repository documents the exploratory pilot on LLM-assisted terminological definition generation. It contains the generation prompts, the documentary and concept-system evidence supplied in each experimental condition, the generated definitions, and the evaluation scores for two LLM configurations.

## Repository contents

- [`prompts/`](prompts/): common generation instruction and 16 concept-specific prompts, including the evidence supplied to the model.
- [`TEST_GPT5.6_Sol_JDTL.xlsx`](TEST_GPT5.6_Sol_JDTL.xlsx): generated definitions and evaluation scores for S1 (GPT-5.6 High).
- [`TEST_GPT6_Astra_JDTL.xlsx`](TEST_GPT6_Astra_JDTL.xlsx): generated definitions and evaluation scores for S2 (GPT-6 High).

The workbook filenames and first worksheet names retain the original system labels (Sol and Astra). Each workbook contains five worksheets: one with the 16 generated definitions, organized by condition and concept, and four concept-specific worksheets with criterion-level scores and additional indicators.

## Experimental setup

The pilot compares two configurations of the OpenAI GPT model family, accessed through the ChatGPT interface using the High reasoning setting. Each definition was generated in a fresh, unpersonalized temporary conversation. The same generation instruction and concept-specific evidence packages were used for both systems.

The four target concepts belong to the Demag KBK light lifting system:

- [track switch](prompts/1_track%20switch/)
- [straight track section](prompts/2_straight%20track%20section/)
- [suspension rod](prompts/3_suspension%20rod/)
- [travel wheel](prompts/3_travel%20wheel/)

Each target concept was tested under four generation conditions:

| Condition | Information explicitly supplied | Prompt file |
| --- | --- | --- |
| P — Prompt-only generation | Target concept and domain | `test_P.txt` |
| D — Documentary grounding | Target concept, domain and documentary evidence | `test_D.txt` |
| T — Concept-system grounding | Target concept, domain and concept-system evidence | `test_T.txt` |
| D+T — Combined grounding | Target concept, domain and both evidence types | `test_DT.txt` |

The design comprises four concepts × four conditions × two systems, with one definition per combination: **32 generated definitions** in total (16 per system).

The conditions distinguish the information explicitly supplied in the prompt. They do not establish that the model's other knowledge sources were isolated; automatic use of built-in retrieval functionalities in the ChatGPT interface cannot be ruled out.

## Evaluation

The pilot operationalizes five evaluation criteria, each scored on a three-point scale (0–2):

| Criterion | Description |
| --- | --- |
| C1 — Conceptual accuracy | Correct representation of the target concept. |
| C2 — Concept-system positioning | Appropriate positioning of the concept within its concept system. |
| C3 — Delimiting characteristics | Inclusion of characteristics that distinguish the target from related concepts. |
| C4 — Evidential support | Support for the definition's conceptual content in the reference materials. |
| C5 — Linguistic and definitional adequacy | Adequacy of the linguistic formulation and compliance with the requested definition format. |

The sum of C1–C5 yields a descriptive score ranging from 0 to 10. The workbooks also report three additional indicators, which are not included in this sum:

- **G**: appropriate genus identified (yes/no), interpreted with attention to the nature of the concept-system relations.
- **S**: supported distinguishing characteristic present (yes/no).
- **CA**: condition adherence (0–2), assessing whether the conceptual content is supported by the evidence supplied in the corresponding condition: 0 = substantive unsupported content; 1 = minor unsupported extrapolation; 2 = fully supported content. CA is not applicable to P.

The first system's definitions were assessed manually by an expert terminologist. The assessment of the second system was AI-assisted and reviewed and validated by the same expert, who was responsible for the final scores. The two sets of scores should therefore not be treated as independent assessor judgments.

For the complete scoring rubric, assessment procedure and interpretation of the results, refer to the paper.

## Using the materials

1. The common instruction is available in [`prompts/template_JDTL_.txt`](prompts/template_JDTL_.txt). It requests a concise English terminological definition in one to three complete sentences, without additional commentary.
2. Select a concept and condition and use the corresponding `test_*.txt` file as the complete prompt in a fresh conversation. The evidence, where applicable, is already included in the file.
3. Compare the resulting definition with the archived output in the relevant workbook and apply the evaluation rubric described in the paper.

The archived outputs and scores support inspection and reanalysis of the original pilot. Repeating the prompts may produce different definitions, owing to variability in generation and changes to model versions and service configurations.

The pilot is exploratory and descriptive. It is not intended as a large-scale statistical validation of the evaluation framework, a comparison of independent model families, or a study of inter-assessor agreement.

## Citation and licence

When using these materials, please cite the accompanying paper, *Towards Evaluation Criteria for LLM-Assisted Definition Generation along the Human–AI Continuum*. See [`LICENSE`](LICENSE) for the repository licence.
