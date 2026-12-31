# CLUEFL: Dataset and Experimental Outputs

Artifacts for **CLUEFL: Knowledge-Guided Agentic Fault Localization for LLM Inference Engines**: OLLAMABENCH dataset and experimental outputs.

## Dataset

`dataset/` contains OLLAMABENCH: 145 issue--fix instances from
[Ollama](https://github.com/ollama/ollama), covering 112 code/script cases and 33 non-code cases.
Each instance provides an issue report (`dataset/issues/row_<id>.txt`), the pre-fix revision
(`base_commit`), and the reference repair-file path. See [dataset/README.md](dataset/README.md)
for the file format and field definitions.

## Experimental outputs

`outputs/` contains three-run prediction outputs for four configurations:
`cluefl_gpt52`, `cluefl_deepseek`, `miniswe_gpt52`, and `miniswe_deepseek`.
Each `run_<n>.jsonl` file contains one prediction record for each of the 145 cases, in the form
`{"case_id": ..., "files": [...]}`, where `files` is the ranked list of candidate repair files.
