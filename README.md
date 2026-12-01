# The Romanization Tax

**How do small open LLMs handle Telugu math problems written in native script, in Roman letters, or mixed with English, and is tokenization the reason?**

Independent study by C.SURYATEJA, [MSC.DATA SCIENCE/2026-2028(GITAM UNIVERSITY HYDERABAD)]. This is not a peer-reviewed publication.

## Summary
We took 250 parallel MGSM math word problems and evaluated three small open models on the same problems in several forms: English, native Telugu, romanized Telugu, and code-mixed (romanized context plus an English question).

- Romanizing Telugu removes most of the models' accuracy: Gemma 4 E2B drops from 93.2% to 10.1%, Gemma 4 E4B from 92.4% to 31.2%, Qwen2.5-3B from 85.2% to 4.9%.
- Native script is handled well by Gemma (E2B 76.9%, E4B 85.0%) but not by Qwen2.5-3B (17.0%).
- Tokenization does not explain the romanization drop: for Gemma, native and romanized Telugu need almost the same number of tokens (1.62x vs 1.66x English) and token inflation does not predict correctness within a condition.
- A second, more natural romanization gives the same accuracy (Gemma 4 E2B 10.9%, Qwen2.5-3B 6.5%; not run for E4B).
- Asking the model to translate to English first does not help, and lowers E4B by 7.3 points.

## Results (accuracy %, 95% bootstrap CI; n = 250 English, 247 other conditions)
| Model | English | Telugu script | Romanized | Romanized (natural) | Code-mixed | Romanized + translate first |
|---|---|---|---|---|---|---|
| Gemma 4 E2B-it | 93.2 (90.0-96.4) | 76.9 (71.7-81.8) | 10.1 (6.5-14.2) | 10.9 (7.3-15.0) | 19.0 (14.2-23.9) | 8.9 (5.7-12.6) |
| Gemma 4 E4B-it | 92.4 (88.8-95.6) | 85.0 (80.6-89.5) | 31.2 (25.5-37.2) | not run | 37.2 (31.2-43.3) | 23.9 (18.6-29.1) |
| Qwen2.5-3B-Instruct | 85.2 (80.8-89.6) | 17.0 (12.6-21.9) | 4.9 (2.4-7.7) | 6.5 (3.6-9.7) | 14.6 (10.1-18.6) | 3.6 (1.6-6.1) |

Figures: `figures/fig1_accuracy.png`, `figures/fig2_inflation_quartiles.png`. All statistics (paired drops, McNemar p-values, token statistics, correlations) are in `tables/`.

## Method in brief
- **Data:** MGSM (Shi et al., 2022): 250 problems, English and professionally translated Telugu. 3 single-sentence problems were removed from Telugu conditions (247 left).
- **Variants:** `en`; `te_native`; `te_roman` (ITRANS transliteration, lower-cased); `te_roman2` (same, with natural nasal spelling, e.g. *pandlu*); `te_mixed` (romanized context + English final sentence).
- **Protocol:** fixed English prompt, step-by-step reasoning in English, final line `Final answer: <number>`; greedy decoding; up to 1536 new tokens; each model's own chat template. Responses cut off before a final answer count as wrong.
- **Statistics:** 95% percentile bootstrap CIs (2000 resamples); paired comparisons on identical problems with exact McNemar tests; Spearman correlation between per-problem token inflation and correctness within each condition.
- **Hardware:** Google Colab, NVIDIA L4, bfloat16, transformers 5.24.0.

## Repository layout
```
README.md
REPORT.pdf                      # the written report (add after you export it)
notebooks/
  romanization_tax_v2_FULL.ipynb   # full pipeline, reproduces everything
  romanization_tax_v3_QUICK_executed.ipynb   # the executed notebook that added te_roman2 (with outputs)
dataset/
  variants.csv, variants.jsonl     # every problem in every form (exact data evaluated)
  mgsm_en.tsv, mgsm_te.tsv         # source files from MGSM
raw/                               # every model response (prompt, response, parsed answer, flags)
tables/                            # all result tables as CSV
figures/                           # result figures
```

## How to reproduce
1. Open `notebooks/romanization_tax_v3_FULL.ipynb` in Google Colab with an L4 or A100 GPU.
2. Run all cells (about 3-4 hours for three models). Results are cached per condition in your Google Drive, so a disconnect only loses the unfinished condition.
3. Outputs appear in `romanization_tax/` on your Drive (`raw`, `dataset`, `tables`, `figures`).

Note: `te_roman2` was run for Gemma 4 E2B and Qwen2.5-3B in a separate follow-up run; the full notebook also runs it for Gemma 4 E4B.

## Limitations
- Both romanization schemes are rule-based conversions of formal written Telugu; real texting varies far more and keeps English loanwords in English spelling.
- Code-mixing is inter-sentential only.
- One benchmark (grade-school math), one language, three small models, 250 problems; do not generalize to larger models, other tasks or other languages.
- The token-inflation analysis is correlational and problem difficulty may confound it.
- One fixed prompt and greedy decoding; batched decoding can differ slightly from batch size 1.
- p-values are not corrected for multiple comparisons.
- Manual data check: [FILL: "X of N sampled romanizations judged readable by the author" OR "not done; data and errors checked automatically only"].
- Error-type labels: [FILL: describe honestly, e.g. "50 failures labelled; labels were first suggested by an AI assistant and verified by the author" OR "automatic labels only"].

## Related work (check each paper yourself before citing)
- Indi-RomCoM: a code-mixed benchmark for romanized Indic-English instructions (arXiv 2606.30790).
- Script Gap: evaluating LLM triage on Indian languages in native vs Roman scripts (arXiv 2512.10780).
- This study differs by using parallel math problems, small open models, two romanization schemes and a token-inflation analysis for Telugu. It is not the first work on romanized Indian languages.

## References
- Shi et al. (2022). Language Models are Multilingual Chain-of-Thought Reasoners (MGSM).
- Cobbe et al. (2021). Training Verifiers to Solve Math Word Problems (GSM8K).
- Gemma 4 and Qwen2.5-3B-Instruct model cards on Hugging Face.

