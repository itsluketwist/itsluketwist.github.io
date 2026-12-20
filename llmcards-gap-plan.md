# LLM quiz: missing areas

The quiz is 30 minutes of broad LLM questions. The topics named in the invitation are **Architecture ·
Distributed training · Evaluation · Post-training**. Days 0–7 of the flashcards cover architecture,
attention, inference and post-training well. Four areas remain, listed by payoff per hour of revision.
Together they make about 35 cards, which is one session.

Card ids in "already covered" refer to existing cards in `_data/llmcards/`, so new cards shouldn't repeat them.

## 1. Pretraining and scaling (~12 cards)

**Why it matters:** there are no cards on it yet, and it's standard quiz material that is formulaic and
quick to learn.

**Already covered:** tokenisation basics (`day1-tokenisation-long`), warmup and cosine decay
(`day3-lr-schedule`), pretraining vs SFT (`sft-pretrain-instruct-long`), forgetting (`ft-forgetting-long`).

**Missing:**
- **Training compute:** $C\approx6ND$ FLOPs ($2ND$ for the forward pass, $4ND$ for the backward).
  For example, 7B parameters on 2T tokens ≈ $8.4\times10^{22}$ FLOPs.
- **Scaling laws:** loss falls as a power law in parameters and tokens,
  $L(N,D)=E+A/N^\alpha+B/D^\beta$. These are fitted from IsoFLOP sweeps of small runs, then
  extrapolated to choose the size of the big run.
- **Chinchilla:** for compute-optimal training, scale parameters and tokens equally, at roughly 20 tokens
  per parameter. Kaplan et al. over-favoured parameters, partly because the LR schedule wasn't matched
  to each run's length.
- **Overtraining:** training far past compute-optimal on purpose, because inference cost grows with
  parameters, not training tokens (Llama 3 8B saw over 15T tokens, about 1,900 per parameter).
- **Data pipeline:** text extraction, language ID, heuristic and model-based quality filters, exact and
  near-duplicate removal (MinHash/LSH), PII and toxicity filtering, and decontamination against benchmarks.
- **Why deduplicate:** it reduces memorisation, wasted compute and evaluation leakage.
- **Data mixture:** chosen by ablations on small proxy models and by scaling-law predictions. Code and
  maths are upweighted for reasoning. Training ends by annealing on high-quality data (mid-training).
- **Schedules:** WSD (warmup–stable–decay) vs cosine. WSD can decay at any point, which suits continued
  training. The largest useful batch size grows during training (critical batch size), and the LR is
  scaled with the batch size.
- **Continued pretraining vs SFT:** continued pretraining adds knowledge or a domain from raw text. SFT
  teaches behaviour and format. Continued pretraining needs general data replayed and the LR warmed up
  again to limit forgetting.
- **Long context:** most tokens are trained at short length, with a long-context stage at the end
  (raising the RoPE base or YaRN; see day 7).
- **Fill-in-the-middle (FIM):** split a document into prefix, middle and suffix, reorder them with
  sentinel tokens (PSM or SPM), and train next-token prediction on the result. At a FIM rate of about
  50%, left-to-right ability barely suffers ("FIM for free"). FIM is what makes infilling in code
  editors possible (Codestral).
- **Tokeniser training:** BPE merges are learned on a representative sample. Vocabulary size trades
  sequence length against embedding and softmax parameters. Edge cases: digits, whitespace, and tokens
  per word in different languages.

## 2. Evaluation (~10 cards)

**Why it matters:** it's named in the invitation, and only code-generation evaluation is covered so far.

**Already covered:** pass@k (`eval-passk-long`), bootstrap confidence intervals (`eval-bootstrap-long`),
designing executable benchmarks and contamination (`eval-benchmark-long`), ablations
(`eval-ablations-long`), perplexity vs agentic ability (`day7-mistral-perplexity`).

**Missing:**
- **Perplexity:** $\exp$ of the mean per-token negative log-likelihood. It is only comparable between
  models with the same tokeniser. **Bits per byte** (total NLL in nats ÷ ($\ln 2$ × bytes)) doesn't
  depend on the tokeniser.
- **During pretraining:** held-out loss per domain, plus small multiple-choice benchmarks scored by
  log-likelihood (generation is unreliable early on), watched as trends across checkpoints.
- **Log-likelihood vs generation:** multiple-choice scoring compares the log-probability of each answer
  continuation, often normalised by length. Generation evaluation samples text, then extracts and checks
  the answer. lm-evaluation-harness modes: `loglikelihood`, `loglikelihood_rolling`, `generate_until`.
- **Cloze vs letter format:** small base models score near chance when they must answer "A/B/C/D", but
  do better when the answer text itself is scored.
- **Why harnesses disagree:** prompt template, few-shot examples, chat template, answer extraction, length
  normalisation, decoding settings and max tokens.
- **Benchmarks, one line each:**
  - MMLU: multiple-choice knowledge across 57 subjects.
  - MMLU-Pro: 10 options and more reasoning.
  - GPQA: graduate-level, "Google-proof" science questions.
  - GSM8K: grade-school maths word problems.
  - MATH: competition maths.
  - HellaSwag: commonsense sentence completion.
  - IFEval: instruction following that can be checked automatically.
  - HumanEval / MBPP: single-function Python.
  - LiveCodeBench: new contest problems added over time, which limits contamination.
  - SWE-bench Verified: resolving real GitHub issues.
- **Instruction models:** human pairwise preferences turned into win rates or Bradley–Terry/Elo ratings
  (Chatbot Arena).
- **LLM-as-judge:** cheap, scalable and fairly well correlated with humans. Its biases are position,
  verbosity (length) and self-preference. Mitigations: swap the answer order, use length-controlled win
  rates, give a rubric or reference answer.
- **Detecting contamination:** n-gram overlap with the training data, scores dropping on rephrased or
  fresh variants, splits by release date, canary strings.

## 3. RAG (~7 cards)

**Why it matters:** it isn't named in the invitation, but it's the topic Mistral quiz reports mention
most, and the basics are cheap.

**Already covered:** nothing. ("Retrieval" in the existing cards means retrieval inside attention.)

**Missing:**
- **Pipeline:** chunk documents → embed them → index → retrieve the top-k for a query → (rerank) → add to
  the prompt → generate, with citations.
- **Chunking:** chunks that are too small lose context; chunks that are too large dilute the embedding
  and waste context. Use overlap, and split along the document's structure.
- **Sparse vs dense vs hybrid:** BM25 matches exact terms (rare names, IDs, code identifiers). Dense
  embeddings match meaning and paraphrases. Hybrid search combines both, e.g. with reciprocal rank fusion.
- **Embedding models:** bi-encoders trained contrastively (InfoNCE) with in-batch and hard negatives.
  Pooling is mean or last-token (for decoder models). Vectors are normalised and compared by cosine
  similarity. Matryoshka training lets vectors be truncated to fewer dimensions.
- **Bi-encoder vs cross-encoder:** a bi-encoder precomputes document vectors, so it's fast and scales. A
  cross-encoder reads the query and document together, which is more accurate but too slow for a whole
  corpus, so it reranks the top candidates.
- **Approximate nearest-neighbour search:** HNSW (graph), IVF (clusters) and PQ (compressed vectors)
  trade recall for speed and memory.
- **Evaluation:** retrieval recall@k, MRR and nDCG; for the answers, faithfulness (groundedness) and
  correctness; and "lost in the middle" (facts in the middle of a long context get used less).
- **RAG vs fine-tuning vs long context:** RAG suits fresh, private or large knowledge and gives
  attribution. Fine-tuning suits behaviour, format and style. Long context is simpler, but its cost
  grows with length and recall from the middle degrades.

## 4. Distributed training top-ups (~5 cards)

**Why it matters:** it's named in the invitation. Day 6 covers the concepts; these cards add the mechanics
interviewers ask follow-ups on.

**Already covered:**
- Day 6: parallelism types (`day6-parallelism`), FSDP and ZeRO (`day6-fsdp-zero`, `day6-zero-stages`),
  all-gather and reduce-scatter in FSDP (`day6-fsdp-collectives`), pipeline bubbles, sequence and context
  parallelism, and effective batch size.
- Day 7: all-to-all in expert parallelism.

**Missing:**
- **Collectives:** broadcast, all-reduce (sum, then give every GPU the result), all-gather, reduce-scatter
  and all-to-all. Ring all-reduce is a reduce-scatter followed by an all-gather. Each GPU sends about
  $2(n-1)/n$ times the data, almost independent of the GPU count, so it is limited by bandwidth.
- **A DDP step on 8 GPUs:** every GPU holds the same weights and runs forward and backward on its own
  microbatch. Gradients are averaged by all-reduce in buckets during the backward pass, overlapping with
  compute. Every GPU then applies the identical optimiser step, with no further synchronisation.
- **FSDP communication:** parameters are all-gathered before the forward pass and again before the
  backward pass, and gradients are reduce-scattered. That is about 1.5× DDP's communication volume, in
  exchange for sharded memory.
- **Checkpoints that resume exactly:** weights, optimiser states, LR scheduler and step, per-GPU RNG
  states, data loader position, and the loss scaler. Sharded checkpoints allow resuming on a different
  number of GPUs.
- **Hardware:** NVLink (inside a node) is much faster than InfiniBand (between nodes), so tensor
  parallelism stays within a node. MFU = achieved model FLOP/s ÷ peak FLOP/s.

## Deliberately skipped

- Debugging scenarios: practise them aloud with the existing cards instead.
- Post-training extras: Magistral, process reward models, rejection sampling.
- Multimodal, quantisation methods, and extra Mistral Large 4 details.

## Sources

[Chinchilla](https://arxiv.org/abs/2203.15556) · [Llama 3](https://arxiv.org/abs/2407.21783) ·
[FIM](https://arxiv.org/abs/2207.14255) ·
[lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) ·
[Dense Passage Retrieval](https://arxiv.org/abs/2004.04906) ·
[Lost in the Middle](https://arxiv.org/abs/2307.03172) ·
[PyTorch FSDP](https://docs.pytorch.org/docs/stable/fsdp.html)
