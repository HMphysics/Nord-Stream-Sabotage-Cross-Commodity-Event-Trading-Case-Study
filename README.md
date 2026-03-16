# Nord Stream Sabotage — Cross-Commodity Event Trading Case Study

## Author
**Héctor Melchor Aliz** | Quantitative Analyst

## Summary
Analysis of the Nord Stream pipeline sabotage (September 26, 2022) and its
cross-commodity impact on European TTF gas, German baseload power, and EU ETS
carbon markets. Includes a concrete trade proposal (Long TTF / Short EUA spread),
a risk framework with scenario analysis, and an AI/LLM workflow for systematic
event-driven trading.

## Repository Structure

```
project/
├── README.md                     
├── case_study.pdf                ← Main 
├── analysis.py                   ← Proxy data generation + chart code
├── proxy_data.csv                ← Generated price series (Aug-Nov 2022)
├── summary_stats.csv             ← Key impact metrics
├── ai_workflow_templates.md      ← LLM prompt templates (4 modules)
```

## Data Disclaimer
All price series are **proxy reconstructions** calibrated to publicly reported
settlement levels from Reuters, ICIS, and exchange data available in news
archives. They are not actual tick-by-tick or official settlement data.
This approach is clearly documented in the code and the case study.

## How to Reproduce

```bash
pip install pandas numpy matplotlib reportlab
python analysis.py          # generates charts/ and CSV files
python generate_pdf.py      # generates case_study.pdf
```

## Key Findings
- **TTF gas** spiked ~15% from pre-event close on permanent supply optionality removal
- **German power** followed TTF via the marginal cost (merit order) channel, +14%
- **EU ETS carbon** had a muted, mixed reaction (+8.6%) — coal switching demand
  offset by recession fears
- **Trade edge**: the asymmetric gas vs. carbon response created a relative-value
  opportunity in the TTF/EUA spread
- **Risk discipline**: stop-loss at −10 EUR spread narrowing, max loss 2% of risk budget

## AI Workflow
Four-module LLM pipeline covering event classification → trade structuring →
scenario stress-testing → post-trade review. Total pipeline execution: ~30 min
from event detection to decision-ready. See `ai_workflow_templates.md`.
