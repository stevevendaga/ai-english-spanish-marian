# English-to-Spanish AI translation with MarianMT

A Helsinki NLP translation model converts English sentences to Spanish using a Transformers pipeline.

[Read the notebook](main.ipynb)

## Try it

Try a sentence with dates and named entities and check which details survive translation.

## Setup

Open [main.ipynb](https://colab.research.google.com/github/stevevendaga/ai-english-spanish-marian/blob/main/main.ipynb) in Colab with a GPU. Add `HF_TOKEN` to Colab Secrets and grant this notebook access. Install the packages below in a new first cell, then run the notebook in order.

```python
%pip install -q "python-dotenv" "torch" "transformers>=4.53,<5" "huggingface-hub" "sentencepiece" "sacremoses" "protobuf"
```
