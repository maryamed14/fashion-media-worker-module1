# Reproducible AI Fashion Campaign Images — Module 1

A small engineering experiment for **DataTalksClub — Production AI Agents for Generative Media** (2026), Module 1. The creative goal is to generate winter fashion editorial imagery for independent clothing boutiques and study reproducibility, scene changes and inference latency. This is a prototype, **not an evaluation of garment accuracy**.

## Experiment setup

- **Model:** `Efficient-Large-Model/Sana_1600M_1024px_diffusers`
- **Execution:** Nebius Serverless AI Endpoint (`eu-north1`, Finland), NVIDIA L40S
- **Client:** JupyterLab on Ubuntu WSL2, using HTTP API
- **Image:** 512×512; 20 inference steps; guidance scale 4.5
- **Source course:** [DataTalksClub production-ai-agents-for-media-generation](https://github.com/DataTalksClub/production-ai-agents-for-media-generation)

## Verified Lesson 02 results

The three same-prompt, same-seed (7) generations are byte-identical.

| File | Request latency (s) | SHA-256 |
| --- | ---: | --- |
| `asset-000.png` | 2.2292 | `03338e0907a719544b4a5fd4f199edc72b3321fc35d81c5da31e1f02ac436800` |
| `asset-001.png` | 2.1703 | same |
| `asset-002.png` | 2.1936 | same |

**Median (3 images): 2.1936 seconds.** Request latency includes network time. This result is **not the 10-asset homework benchmark**. See `results/lesson02/metrics.json`. The other example images illustrate changes in seed and scene. The fixed seed did not guarantee visual identity or identical garment details across different prompts.

## Homework 1: GPU Media Worker — pending results

The official [Homework 1](https://github.com/DataTalksClub/production-ai-agents-for-media-generation/blob/main/cohorts/2026/homework/01-consistent-media-generation-on-serverless-gpus/homework.md) requires **10 assets in one run**, the median generation time over those assets, and the projected cost per asset at **N = 1000**.

- [ ] Execute one documented 10-image run (one Endpoint/model load)
- [ ] Save all 10 images and per-request timing measurements
- [ ] Record the applicable hourly GPU price, date/region, and startup/model-load assumptions
- [ ] Calculate and explain `projected_cost_per_asset = (fixed_run_cost / 1000) + marginal_cost_per_asset`
- [ ] Update this README with observed homework metrics before submission

No 10-image median or N=1000 cost is claimed in this repository yet.

## Privacy, licensing, and limitations

- No API tokens, `.env`, or Nebius credentials are committed.
- Prompts use fictional adult models and generic fashion garments rather than branded products.
- A matching seed/hash in one environment does not establish cross-GPU or cross-version determinism.
- Generated images do not certify product fidelity; commercial use needs evaluation and applicable model-license review.

## Repository structure

```text
results/lesson02/   # verified sample images and one 3-image metrics file
README.md           # methods, evidence, and homework status
.gitignore          # prevent accidental secret commits
```
