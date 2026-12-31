# OLLAMABENCH

OLLAMABENCH contains 145 issue--fix instances from [Ollama](https://github.com/ollama/ollama). Each instance has an issue report, a pre-fix repository revision, and one reference repair-file path. There are 112 code or executable-script cases and 33 non-code cases.

## Files

- `cases.csv`: complete case metadata and reference labels.
- `inputs.jsonl`: one localization input per line; contains no repair labels, fixing commits, or pull-request links.
- `labels.jsonl`: one reference label and artifact category per line, keyed by `case_id`.
- `issues/row_<id>.txt`: UTF-8 issue-report inputs, preserved byte-for-byte from the experiment task files.

Case identifiers retain the experiment's case numbers and are not contiguous. Match files by `case_id`, not by line number.

## One instance

For Case 86, `inputs.jsonl` contains the localization input:

```json
{"case_id":"row_86","repository":"ollama/ollama","base_commit":"abed273de3a6183d734f0f3f0f129d7bd08ac4b4","issue_report":"issues/row_86.txt"}
```

Read the report at `issue_report` and inspect the repository at `base_commit`. The corresponding
evaluation-only entry in `labels.jsonl` is:

```json
{"case_id":"row_86","repair_file":"llm/ext_server/server.cpp","artifact_type":"code_or_executable_script"}
```

The issue is the question given to the localizer; the reference file is the answer used by the scorer.

## Case fields

| Field | Meaning |
| --- | --- |
| `case_id` | Stable case identifier, for example `row_86`. |
| `repository` | Upstream repository, `ollama/ollama`. |
| `base_commit` | Full Git commit identifying the pre-fix snapshot used for localization. |
| `issue_report` | Path to the report, relative to this `dataset/` directory. |
| `repair_file` | Reference repository-relative repair-file path, retaining its Git filename capitalization. |
| `artifact_type` | `code_or_executable_script` or `non_code`. |
| `fix_commit` | Recorded fixing commit, for reference and evaluation only. |
| `pull_request` | Upstream pull-request URL, for reference only. |
| `report_sha256` | Checksum of the report file. |

## Using the dataset

For localization, give the method only the report referenced by `inputs.jsonl` and the repository snapshot at `base_commit`. Keep `labels.jsonl`, `cases.csv`, fixing commits, and post-fix material outside the model's inputs.

The reports may include reporter-provided logs, stack traces, and reproduction commands. These are report contents; downloading a snapshot does not require running those commands or executing the target software. Reports are not re-fetched from live issue pages, so subsequent edits to upstream reports do not change these inputs. Some report titles combine related reports, and some bodies are sparse; the release preserves the experiment inputs without filling in missing text.

Source snapshots are distributed through the original repository rather than duplicated here. Each case's snapshot can be obtained from `ollama/ollama` at the commit specified in `base_commit`. Downloading all distinct revisions can require substantial disk space.

Upstream issue text and repository files retain their respective original terms and attribution through the supplied source references.
