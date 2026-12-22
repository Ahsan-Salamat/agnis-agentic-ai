# AGNIS AI | Engineering case study

## Objective
Build an extensible agentic AI platform from raw Python and HTTP APIs before adopting agent frameworks.

## Engineering approach
The CLI passes conversation state to a bounded agent loop. Gemini selects tools; a registry validates arguments with Pydantic and dispatches approved Python handlers. Tool results return to the model for synthesis. Knowledge retrieval embeds queries and ranks locally indexed document chunks using cosine similarity.

## Observed integration results
| Scenario | Latency | Generation API calls | Tool calls | Total reported generation tokens |
|---|---:|---:|---:|---:|
| Technology lookup | 3.66 s | 2 | 1 | 611 |
| Replacement policy | 2.78 s | 2 | 1 | 1033 |
| Missing subscription price | 10.54 s | 3 | 2 | 2270 |
| Simple arithmetic | 1.53 s | 1 | 0 | 902 |
| Policy comparison | 2.72 s | 2 | 1 | 2065 |

These are individual observed CLI runs, not benchmark averages. Embedding calls are not included in generation API counters. The demonstration corpus contains fictional support policies.

## Retrieval evidence
A paraphrased replacement query ranked the correct passage first (cosine similarity 0.7367), ahead of the premium support passage (0.6219). The assistant cited source identifiers and acknowledged that subscription pricing was absent.

## Debugging and decisions
- Resolved package import mismatch during development.
- Corrected function-response role handling after a second-turn HTTP 400.
- Preserved original model content for subsequent tool turns.
- Added a bounded execution loop and aggregated generation token usage.
- Identified case-sensitive CLI commands and ticket identifiers; fixes proposed, retest pending.

## Limitations
Small demonstration corpus; no formal retrieval benchmark; PDF ingestion and overlapping chunks await runtime verification; no durable memory or production deployment. Local source code has not been published in this repository.
