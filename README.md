# Multimodal RAG with visual evidence: a 1-week prototype


[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/husseinsayedah/multimodal-rag-evidence/blob/main/notebooks/01_setup_and_pages.ipynb)

**Question:** on financial and insurance documents full of tables and charts, does retrieving and reading *page images* beat classic *text* RAG, and can the model show *where* its answer comes from?

> 1-week prototype, inspired by the internship topic "Multimodal RAG with Verifiable Visual Evidence Grounding" (BNP Paribas Cardif). Built on public documents only.

## Results

*(fill in on day 6)*

| | Text RAG | Multimodal RAG |
|---|---|---|
| Right page in top 3, text questions | … | … |
| Right page in top 3, table questions | … | … |
| Right page in top 3, chart questions | … | … |
| Correct answers | … | … |
| Evidence box on the right region (checked cases) | — | … / … |
| Seconds per question | … | … |
| GPU memory | … | … |

*(add 2–3 screenshots of pages with the evidence box drawn)*

**Key findings:** *(3 bullets: where each approach wins, the main failure mode, the cost of accuracy)*

## The problem

Classic RAG converts PDFs to text. Tables lose their rows and columns, and charts often disappear entirely. For example, this table:

| | Plan A | Plan B |
|---|---|---|
| Deductible | 150 EUR | 300 EUR |

comes out of text extraction as `Plan A / Plan B / Deductible / 150 EUR / 300 EUR`, and the model can no longer tell which value belongs to which plan.

In the corpus used here, **…% of pages are "text-poor"** (under 200 extractable characters): charts, infographics and scans that text RAG can barely see. *(from notebook 01)*

## Approach

1. **Text baseline:** extract text per page → chunk → embed → retrieve → LLM answers.
2. **Multimodal pipeline:** render each page as an image → retrieve pages with a ColPali-family model → a vision-language model answers from the page images and returns an **evidence box** on the page.
3. **Same questions, same metrics** for both.
## Tech stack

| Tool | Role |
|---|---|
| PyMuPDF | Renders PDF pages to images, extracts page text, and locates text on the page (for evidence boxes) |
| ColPali-family model | Retrieves pages directly from their images (day 3) |
| Vision-language model | Answers from page images and returns an evidence box (days 4–5) |
| pandas | Question set and results tables |

*Note: PyMuPDF is used under its open-source AGPL license.*
## Data

Public documents from bnpparibascardif.com (download links in `notebooks/01_setup_and_pages.ipynb`). PDFs and page images are not stored in this repo.

| Document | Content | Language |
|---|---|---|
| SFCR 2024, group | Text + tables | FR |
| SFCR 2024, BNP Paribas Cardif SA | Text + tables | FR |
| SFCR 2024, Cardif IARD | Text + tables | FR |
| SFCR 2020 annexes (QRT) | Dense tables | FR |
| Business Report 2025 | Key figures, charts | EN |

**Evaluation set:** 20 hand-written questions (≈6 text, 7 table, 7 chart), each with the correct answer, page, and (for some) an evidence box. See `data/questions.csv`.

## Metrics

- **Page recall@3:** is the page containing the answer among the top 3 retrieved?
- **Answer accuracy:** is the answer correct (checked by hand; exact value match for numbers)?
- **Evidence localization:** does the predicted box overlap the correct region (IoU ≥ 0.5)?
- **Cost:** seconds per question and GPU memory.

## How to run

1. Open `notebooks/01_setup_and_pages.ipynb` in Google Colab and run it (downloads documents, renders pages, checks the questions file).
2. *(day 2)* `02_text_baseline.ipynb`
3. *(days 3–5)* `03_multimodal.ipynb`

## Limitations

*(be honest: 20 questions, 5 documents, one week, answers checked by hand…)*

## Next steps

- Multimodal reranking of the top pages
- Agentic navigation: retrieve more pages when evidence is insufficient, stop when it's enough
- LoRA fine-tuning on synthetic questions; more languages and document types

## References

- Faysse et al., *ColPali: Efficient Document Retrieval with Vision Language Models*, ICLR 2025
- Yu et al., *VisRAG: Vision-based Retrieval-Augmented Generation on Multi-modality Documents*, ICLR 2025
- Ma et al., *VISA: Retrieval Augmented Generation with Visual Source Attribution*, ACL 2025

