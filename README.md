# GenAI Lab Experiments

11 short scripts from my generative AI lab course, using the Google Gemini API. Each one shows a single idea, and together they build up to a small RAG pipeline that you can read in one sitting.

## Start here

**Experiment 7 is a RAG pipeline with no framework**, in about 100 lines:

1. Split the documents into chunks, one per line.
2. Turn each chunk into a vector with a Gemini embedding model.
3. For each question, find the 2 closest chunks by cosine similarity.
4. Ask Gemini to answer using only those chunks.

**Experiment 8 scores answers with the RAG Triad:** is the context relevant, is the answer supported by it, and does it address the question? One of its two test cases is a made-up answer that should score low on support.

## All experiments

| # | Topic | What it does |
|---|---|---|
| 1 | LLM parameters | Runs one prompt at temperatures 0.0, 0.7 and 1.2 |
| 2 | Evaluation | Asks Gemini to score answers for toxicity, bias, fluency, accuracy and relevance |
| 3 | Keyword search | Finds a word in a file with regex, and shows the lines around it |
| 4 | Embedding search | Ranks lines by meaning with embeddings and cosine similarity |
| 5 | Reading documents | Pulls the patient name, date and report type from PDF and text files |
| 6 | Question bank | Writes 10 questions to an Excel file |
| 7 | RAG pipeline | Answers the first 3 of those questions from the documents of experiment 5 |
| 8 | RAG Triad | Scores context relevance, groundedness and answer relevance |
| 11 | Prompting | Compares zero-shot, one-shot and few-shot prompts |
| 12 | Chain of thought | Compares a plain prompt with "think step by step" |
| 13 | Fine-tuning data | Writes a small training file, and simulates the tuning job |

## Run it

```bash
git clone https://github.com/Soum-Code/GenAI-Lab-Experiments.git
cd GenAI-Lab-Experiments
pip install -r requirements.txt
```

Get a free key from [Google AI Studio](https://aistudio.google.com) and put it in the script you want to run, where it says `YOUR_GEMINI_API_KEY`. Don't commit it.

The RAG pipeline needs the files that experiments 5 and 6 create, so run them in this order:

```bash
python GenAI_Lab_Experiments/exp5_medical_report_reader.py
python GenAI_Lab_Experiments/exp6_question_bank_excel.py
python GenAI_Lab_Experiments/exp7_rag_pipeline.py
```

Experiments 3, 5 and 6 don't call Gemini, so they work without a key.

## Good to know

- These are teaching examples on tiny samples, not benchmarks. The medical reports are invented.
- Experiment 13 doesn't really fine-tune a model. The job and its status messages are simulated.
- In experiments 2 and 8 an LLM does the scoring, so treat the scores as a guide.

## License

[MIT](LICENSE)
