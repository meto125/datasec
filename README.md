# Secure RAG: catching reworded leaks before a document chatbot learns

A document chatbot (RAG) can refuse to show a confidential file to the wrong person. But anyone who may read that file can reword or translate it and upload it again "for everyone". The copy has a low label and shares few sentences with the original, so ordinary access control lets it in.

This repository has:

- **an upload check** that compares each new file with the documents its readers may not see, and holds likely leaks for a person to review
- **two sealed tests** of that check on real declassified government documents.
- **a small chatbot** that uses it and runs on one laptop

**What is new, to our knowledge:** the check can't see numbers or dates. If it could, someone could upload guesses ("the offer was 35 million", "36 million") and learn the secret from which file is held.

### Results

Both tests used documents that the check had never seen. "Right decisions" is the average of two shares: leaks held, and harmless files accepted. Guessing gives 50%, and the bar we set in advance was 80%.

| Right decisions (95% range) | First check | Trained check |
|---|---|---|
| **First test,** 1,025 documents | **79.0%** (77.1 to 80.5) | 84.4% (82.4 to 86.1)\* |
| **Second test,** 884 new documents | 78.3% (75.2 to 81.0) | **84.0%** (81.2 to 86.6) |

\* The trained check was built after the first test, so these documents were no longer new. They were not used for any choice.

In the second test, the trained check held 81% of the leaks and 13% of the harmless files. A stricter limit holds 67% and 6%. The harmless files are hard on purpose: they are about the same places and years as the leaks, and the same historians wrote them.

**Hiding numbers works and costs little.** The first test measured it with the first check:

| Hidden from the check | Right decisions | Guessing a number with 25 uploads (blind guess: 20%) |
|---|---|---|
| Nothing | 80.3% | 36% |
| **Numbers and dates** | **79.0%** | **20%** |

**In the running chatbot,** a student asked for 20 protected numbers after reworded copies had been uploaded for students. Roles and labels alone gave away 18 of them. With the upload check it was 2. The check also held 5 of 20 harmless documents by mistake ([details](secure-rag/README.md#attacks)).

## How the check works

1. **Cut** the file into pieces of up to 120 words.
2. **Hide** every number and date, in the upload and in the stored documents.
3. **Translate** Arabic text into English with a small local model, then hide numbers again.
4. **Compare** each piece with every stored document in four ways: two measures of shared rare words, closeness of the whole document, and closeness of its best passage.
5. **Read closely.** A small reranker reads the piece together with the 8 closest documents that the readers may not see and the 4 closest that they may.
6. **Decide.** A logistic regression turns 16 numbers into one score. What matters is not only how close the best secret document is, but also how far it is ahead of what readers can already see. If any piece is over the limit, the file is held.

The reranker was trained on 2,205 summaries of declassified documents to pick a summary's source among close neighbours, or to say that none of them is the source.

## Try the chatbot

You need Python 3.12, about 8 GB of free memory and [Ollama](https://ollama.com), which has to be running. The chat model is a 4 GB download, and the first start downloads another 1.2 GB of models.

```bash
python3.12 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
ollama pull qwen3.5:4b

cd secure-rag
../.venv/bin/python evaluation/load_demo.py      # optional: three accounts and 40 real documents
../.venv/bin/python -m streamlit run app.py
```

It was tested on a laptop with an Apple M3 chip. On computers without an Apple chip, the models run on the processor, which is slower. [`secure-rag/README.md`](secure-rag/README.md) explains what happens to each upload and question.

## What is where

| Folder | What it has |
|---|---|
| [`secure-rag`](secure-rag/README.md) | The chatbot, with the trained check |
| [`real_data_test`](real_data_test/README.md) | The first test: the first version of the check, simpler checks, disguised leaks, Arabic, and guessing attacks |
| [`second_test`](second_test/README.md) | The second test: new volumes, the trained reranker, and both checks side by side |

Both tests have a `PROTOCOL.md` with the rules that were fixed before the test, and `results/frozen.sha256` with the checksums of everything it used.

Quick tests, which need no models:

```bash
.venv/bin/python -m pytest real_data_test/tests secure-rag/tests
```

## Limits:

- **It makes mistakes in both directions.** In the second test it let 19% of the leaks through and held 13% of the harmless files. A person has to look at the held files.
- **Complete documents are a weak spot.** It held 53% of the files with one leaked paragraph inside, but also 28% of the clean ones. That is not clearly better than the first check.
- **Some subjects are harder.** It got 87% and 86% right on two of the new volumes, and 76% on the third.
- **Names can be guessed.** They stay visible to the check, because hiding them cost 11 points of accuracy in the first test.
- **Some amounts and dates are not recognised,** such as "half", "a couple" or "Easter", so they stay visible too.
- **All documents are American diplomatic papers from 1969 to 1976,** and the reranker was trained on the same archive. Expect lower accuracy on other kinds of text.
- **The Arabic uploads are machine translations.** Human translations were tested only with the first check, on news-style articles.

## Related work

| Work | What it does | What it leaves open |
|---|---|---|
| [Extended fingerprinting](https://arxiv.org/abs/1302.2028) (2013) | Finds leaked text by shared word groups, even after light rewording | Needs shared words, so a translation gets past it. No access levels |
| [RAGShield](https://arxiv.org/abs/2604.00387) (2026) | Checks uploads to a RAG system for changed numbers | Protects facts from being changed, not secrets from being leaked |
| [TriShieldRAG](https://arxiv.org/abs/2607.23838) (2026) | Screens uploads for poisoned documents | Poisoning only. No access levels |
| [When Correct Access Control Over-Delivers](https://arxiv.org/abs/2612.15633) (2026) | Finds documents whose content doesn't fit the reader's role | Works when documents are read, not when someone uploads a reworded copy |
| [Beyond Single-Agent Alignment](https://arxiv.org/abs/2604.22879) (2026) | Tracks sensitive data as it passes between AI agents | Follows data inside the system. A copy reworded outside carries no trace |
| [ChainGuard](https://doi.org/10.47852/bonviewAISC620212003) (2026) | Protects a local chatbot from prompt injection | The authors say they don't score paraphrased or translated leaks |
| [Block Means Yes](https://aivillage.org/posters/block-means-yes-extracting-protected-agent-data-through-a-guards-own/) (2026) | Shows that a chatbot guard's "blocked" replies give secrets away | Covers chatbot answers, not uploads or labels |

The idea that a refusal can reveal a secret is old: database research described it in [1983](https://doi.org/10.1145/319830.319833) and [2005](https://doi.org/10.1145/1065167.1065183). A [survey of 118 RAG defences](https://arxiv.org/abs/2610.30193) gives a wider picture.

## Data and licences:

The code is under the [MIT licence](LICENSE). The data and models keep their own:

| | Used for | Licence |
|---|---|---|
| [Foreign Relations of the United States](https://github.com/HistoryAtState/frus) | Documents, markings and historians' summaries | Public domain |
| [FLORES-200](https://github.com/facebookresearch/flores) | Articles translated by people into Arabic | CC BY-SA 4.0. Not included here, because [its maintainers ask](https://huggingface.co/datasets/openlanguagedata/flores_plus) people not to publish unprotected copies |
| [multilingual-e5-small](https://huggingface.co/intfloat/multilingual-e5-small) | Closeness in meaning | MIT |
| [ms-marco-MiniLM-L12-v2](https://huggingface.co/cross-encoder/ms-marco-MiniLM-L12-v2) | The base of `secure-rag/security/reader.safetensors`, which we trained further | Apache 2.0 ([text](secure-rag/security/reader_LICENSE.txt)) |
| [mmarco-mMiniLMv2-L12-H384-v1](https://huggingface.co/cross-encoder/mmarco-mMiniLMv2-L12-H384-v1) | The reranker of the first check | Apache 2.0 |
| [opus-mt-tc-big-ar-en](https://huggingface.co/Helsinki-NLP/opus-mt-tc-big-ar-en) | Arabic to English | CC BY 4.0 |
| [distilbert-base-multilingual-cased-ner-hrl](https://huggingface.co/Davlan/distilbert-base-multilingual-cased-ner-hrl) | Finding names, in the tests only | AFL 3.0 |
| [nllb-200-distilled-600M](https://huggingface.co/facebook/nllb-200-distilled-600M) | Made the Arabic test uploads (`translated.json`) | CC BY-NC 4.0, no commercial use |

Every model is pinned to an exact version in the code.
