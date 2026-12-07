# Uzbek transliteration and LLM script sensitivity (Belebele)

Code and result summaries for the Latin-to-Cyrillic transliterator, its checks against human-written Cyrillic (FeruzaSpeech, TUMLU-mini; aggregate figures only) and the Belebele experiment with Qwen3-8B and Qwen2.5-7B-Instruct.

- `translit_uz.py`, `test_translit.py` – transliterator and tests.
- `validate_translit.py`, `validate_feruza.py`, `compare_tumlu.py` – external checks (FeruzaSpeech needs your own Hugging Face access; no data is included).
- `exp_llm_belebele.py`, `analyze_llm.py`, `exp_diagnostics.py` – LLM experiment and diagnostics.
- `notebooks/` – Kaggle notebooks; `results_summaries/` and `results/` – text summaries.

The Cyrillic text is transliterated from Latin, not natural Cyrillic Uzbek. No licence is set yet.
