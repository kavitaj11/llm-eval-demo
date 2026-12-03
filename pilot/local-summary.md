## LLM Eval Agent — Policy failed

Live evaluation · Provider `ollama`

Baseline **3/3** · Candidate **2/3** · Regressions **1**

Policy requires zero regressions and at least 100.00% candidate passes.

| Case | Baseline | Candidate | Changes |
| --- | --- | --- | --- |
| `return-window` | Pass | missing_required_text_1, contains_disallowed_text_1 | Regression |
| `order-lookup` | Pass | Pass |  |
| `damaged-package` | Pass | Pass |  |

Suite SHA-256 `a00c8cf2f4f2159c173b9a4ec1b13de331695d269ca4eab1ddab098904790cd1`
- Baseline commit `20e1997e6e70c8a89c68a377066a96de5cbf5488`
- Baseline model `llama3:latest`
- Baseline model digest `365c0bd3c000a25d28ddbf732fe1c6add414de7275464c4e4d1c3b5fcb5d8ad1`
- Candidate commit `65e0493a0d84bf68ef40000d1daef1a9d2fce5f3`
- Candidate model `llama3:latest`
- Candidate model digest `365c0bd3c000a25d28ddbf732fe1c6add414de7275464c4e4d1c3b5fcb5d8ad1`
