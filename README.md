# ADAM-GPT — Tokenizer Case Study

## Character-Level vs. Byte-Level BPE Tokenization

A small experimental study comparing **character-level tokenization** with a custom **byte-level Byte Pair Encoding (BPE)** tokenizer trained on the **Tiny Shakespeare** corpus.

The experiment is part of **ADAM-GPT**, an educational Transformer language-model project built from scratch to understand the components behind modern language models.

---

## 📄 Research Report

### [Read the Full Case Study →](https://doi.org/10.5281/zenodo.24622406)

The report covers:

- Character-level tokenization
- Byte-level BPE tokenization
- BPE training procedure
- Vocabulary construction
- Token compression
- Training/validation token statistics
- Comparison between the two approaches
- Limitations and future experiments

> **Note:** The current study evaluates tokenizer-level differences. A controlled Transformer training comparison is planned as the next stage.

---

## 🔬 Experiment

### Dataset

**Tiny Shakespeare**

| Property | Value |
|---|---:|
| Total characters | 1,115,394 |
| Training characters | 1,003,854 |
| Validation characters | 111,540 |

The same corpus split is used for the tokenizer experiment.

---

## 🧩 Tokenizers

### Character-Level

The character tokenizer represents each character as an individual token.

```text
"To be, or not to be"
        ↓
["T", "o", " ", "b", "e", ",", " ", ...]
```

This approach is simple and gives a relatively small vocabulary, but sequences become long.

### Byte-Level BPE

The custom BPE tokenizer starts with the 256 possible byte values and learns frequent byte-pair merges from the training corpus.

```text
Raw text
   ↓
UTF-8 bytes
   ↓
Frequent pair discovery
   ↓
BPE merges
   ↓
Token sequence
```

The experiment used **1,000 learned merges**.

Therefore:

\[
V = 256 + 1000 = 1256
\]

The resulting vocabulary contains **1,256 tokens**.

---

## 📊 Results

| Metric | Character-Level | Byte-Level BPE |
|---|---:|---:|
| Base vocabulary | Character set | 256 bytes |
| Learned merges | 0 | 1,000 |
| Vocabulary | Character-dependent | **1,256** |
| Training sequence elements | 1,003,854 | **373,664** |
| Validation sequence elements | 111,540 | **44,285** |
| Approx. training chars/token | 1.00 | **2.69** |
| Approx. validation chars/token | 1.00 | **2.52** |

### Token reduction

For the training split:

\[
1-\frac{373664}{1003854}
\approx 62.77\%
\]

For the validation split:

\[
1-\frac{44285}{111540}
\approx 60.29\%
\]

The BPE tokenizer therefore represents the corpus using substantially fewer sequence elements than character-level tokenization.

---

## 🛠️ Implementation

The tokenizer is implemented in Python as part of the ADAM project.

Main components include:

```text
src/
├── adam/
│   └── tokenizer.py
│
└── scripts/
    └── train_bpe.py
```

Generated tokenizer artifacts include:

```text
artifacts/
└── bpe/
    ├── bpe_vocab.json
    ├── bpe_merges.json
    ├── bpe_tokenizer_config.json
    ├── train.bin
    └── val.bin
```

The encoded datasets use `uint32` token IDs.

---

## ✅ Validation

The tokenizer was tested using encode/decode round-trip checks.

```text
Encode/decode tests: PASSED
```

The generated training and validation token files were also successfully produced from the Tiny Shakespeare corpus.

---

## 📈 What This Experiment Shows

The experiment demonstrates an important trade-off in language-model tokenization:

**Character-level**

- Very simple
- Small conceptual vocabulary
- Long sequences
- More Transformer positions required

**Byte-level BPE**

- Larger vocabulary
- Shorter sequences
- Learns reusable byte patterns
- More efficient sequence representation

However, fewer tokens do **not** automatically mean better language-model performance.

The next experiment is therefore to train separate Transformer models using the two tokenizers under controlled conditions and compare:

- Training loss
- Validation loss
- Bits-per-byte
- Perplexity
- Training time
- Number of tokens processed
- Generation quality

---

## 🧪 Reproducibility

Clone the repository:

```bash
git clone https://github.com/RajeshPhulwaria006/ADAM.git
cd ADAM
```

Install the project environment:

```bash
uv sync
```

Train the BPE tokenizer:

```bash
uv run python src/scripts/train_bpe.py
```

The generated artifacts will be written to:

```text
artifacts/bpe/
```

---

## 📚 Project

**ADAM-GPT** is a from-scratch educational implementation of a Transformer language model.

The project is being developed to study the individual components behind modern language models rather than relying entirely on high-level libraries.

Current areas include:

- Tokenization
- Dataset preparation
- Batching
- Transformer architecture
- Attention
- Language-model training
- Text generation
- Model evaluation

---

## 🔗 Links

**Source Code:**  
https://github.com/RajeshPhulwaria006/ADAM

**Research Report:**  
[Read the PDF report](https://doi.org/10.5281/zenodo.24622406)

---

## 📌 Status

**Tokenizer research stage**

Character-level and byte-level BPE tokenization have been implemented and evaluated on Tiny Shakespeare.

The next stage is a controlled Transformer comparison using both tokenization strategies.

---

## Author

**Rajesh Phulwaria**

BCA Student · AI/ML Research & Engineering

GitHub: [RajeshPhulwaria006](https://github.com/RajeshPhulwaria006)
