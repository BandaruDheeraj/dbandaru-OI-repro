# OpenInference Repro Notebooks

Portable Google Colab notebooks for OpenInference instrumentation repros.

## Convention

All repro notebooks for OpenInference instrumentation bugs should live in this repository as Colab-ready `.ipynb` files. Keep notebooks self-contained, avoid committed credentials, and prefer Colab secrets such as `ARIZE_SPACE_ID`, `ARIZE_API_KEY`, and provider API keys.

## Notebooks

- `google-adk/repro_issue_3399_colab.ipynb` - Google ADK issue #3399 repro for raw ADK event outputs, missing agent input, blank merged tool I/O, and unclassified `send_data` spans.

## Colab

Open the Google ADK repro directly in Colab:

https://colab.research.google.com/github/BandaruDheeraj/dbandaru-OI-repro/blob/main/google-adk/repro_issue_3399_colab.ipynb
