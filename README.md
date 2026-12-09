# BailClair: multi-agent RAG analyzer for student rental leases

> Upload a French rental lease (PDF or photos). LLM agents split it into clauses, check each clause against the law retrieved from a vector database, and write a sourced report: **illegal**, **potentially abusive** or **compliant**.

**Team project**, Advanced Deep Learning course, ESPRIT (5th year, Data Science), 2026–2027.
Team: Nesrine Rouissi, Lobna Ben Youssef, Ghada Azouz, Amen Laatig, Rawen Mezzi, Wiem Ben M'sahel. Supervisor: Ghassen Fodha.
Repository maintained by [@lobna06](https://github.com/lobna06).

![BailClair: agents at work](docs/images/app_agents.jpg)

---

## The problem

Students often sign leases containing clauses that French law forbids (unjustified fees, banned penalties, wrong notice periods) without knowing it. Checking a lease means reading the 1989 housing law, three decrees and the recommendations of the *Commission des clauses abusives* (CCA). BailClair automates that check and always cites its sources.

## How it works

![Architecture](docs/images/architecture_bailclair.jpg)

1. **Reception**: text is extracted from the PDF; photos and scans are read with Gemini vision.
2. **Master agent**: checks that the document is a lease, detects whether it is furnished or not, and splits it into clauses (structured JSON output).
3. **Lawyer agents** (master–worker pattern, 5 clauses in parallel): each clause is embedded, the closest legal passages are retrieved from **Qdrant** (law, CCA, charges), and the agent gives a verdict grounded only in those passages.
4. **Writer agent**: builds the final report by category, with the number of clauses computed in code rather than by the LLM.
5. **Chat agent**: answers follow-up questions with two Qdrant search tools (law, CCA) and conversation memory.

The whole pipeline is an **n8n** workflow (61 nodes) running in Docker. A **React** front end submits the lease, polls the analysis status and displays the report.

| | |
|---|---|
| ![Report](docs/images/app_rapport.jpg) | ![Chat](docs/images/app_chat.jpg) |

## Retrieval evaluation

The legal corpus (law 89-462, decrees 87-712, 87-713 and 2015-587, CCA recommendation: **331 passages**) was chunked with several strategies and evaluated on **30 annotated questions** ([`evaluation/questions_test.json`](evaluation/questions_test.json)).

| Chunking strategy | Hit@1 | Hit@3 | Hit@5 | Hit@10 | MRR |
|---|---|---|---|---|---|
| A: one chunk per article | 0.433 | 0.700 | 0.867 | 0.967 | 0.607 |
| A + source filter | 0.433 | 0.733 | 0.933 | 0.967 | 0.617 |
| **A+: structure and context** | **0.733** | **0.967** | **0.967** | **1.000** | **0.844** |
| A+ + source filter (kept) | 0.733 | 0.967 | 0.967 | 1.000 | 0.844 |

Source: [`evaluation/tableau_comparaison_aplus.csv`](evaluation/tableau_comparaison_aplus.csv) and [`evaluation/tableau_comparaison_filtre.csv`](evaluation/tableau_comparaison_filtre.csv). Details per question: [`evaluation/evaluation_retrieval.pdf`](evaluation/evaluation_retrieval.pdf).

## My contribution

- Contributed to the RAG pipeline: embeddings, the Qdrant collections and the n8n workflows.
- Evaluated retrieval on 30 annotated questions, comparing the chunking strategies with Hit@k and MRR.

The rest of the application (agents, prompts, front end, report) was built by the team.

## Tech stack

`n8n` · `Google Gemini` (agents, vision, embeddings) · `Qdrant` · `React` + `TypeScript` + `Tailwind` · `Python` · `Docker` · prompt engineering (role prompting, structured outputs, RAG grounding)

## Repository layout

```
n8n/            n8n workflow exports (credentials removed) and the original run guide (French)
app/            React front end (Vite)
ingestion/      script that loads the pre-computed chunks and vectors into Qdrant
data/           legal corpus (public French legal texts, JSON)
evaluation/     chunking notebook, test questions, retrieval results
test_contracts/ fictitious leases (PDF and photos) with the expected answers
docs/           technical report, prompt library, screenshots
```

## Run it locally

Requirements: Docker Desktop, Node.js 18+, and a Google AI Studio (Gemini) API key.

```bash
# 1. Qdrant
docker run -d -p 6333:6333 -v qdrant_data:/qdrant/storage --name qdrant qdrant/qdrant

# 2. Load the pre-computed vectors (no Gemini call needed)
cd ingestion
docker run --rm -v "$PWD:/data" -w /data python:3.12-slim \
  bash -c "pip install -q qdrant-client && python remplir_qdrant.py"

# 3. n8n: import n8n/API_Analyseur_de_bail.json and n8n/Erreurs_analyse_de_bail.json,
#    then create the Gemini and Qdrant credentials (every credential is marked A_RECONFIGURER)

# 4. Front end
cd ../app
npm install
npm run dev
```

The full step-by-step guide is in [`n8n/README_fr.md`](n8n/README_fr.md) (in French). The Gemini key is stored only in n8n credentials, never in the code or the front end.

## Limits

- Student project: the report is **not legal advice**.
- Analysis takes 1 to 3 minutes per lease and depends on the Gemini free-tier quota.
- The test leases in `test_contracts/` are fictitious (imaginary people and addresses).
