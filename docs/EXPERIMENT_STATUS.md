# Experiment status and interpretation

## Historical studies

The 200k reward-design and VLM outcome reports are imported unchanged from the pinned research source. Refer to their tables for per-arm seed counts, budgets, exclusions and reported findings.

## Extended 500k study

The planned design contains 60 primary runs: 4 tasks × 5 methods × 3 seeds. Extra-seed and Kaggle duplicate execution definitions are retained for provenance; they are not automatically counted as independent primary results. Do not select duplicate runs based on performance.

Final results from active A100 and IIITD workspaces are not automatically available in this GitHub snapshot. Before reporting a final result, check the run's DONE marker, result.json training steps, seed, method and environment. Preserve evaluation logs, configurations and model checkpoints separately.

## Methodological controls

- The scripted teacher compares summed environment rewards over trajectory segments with symmetric 15% label noise. Noise is not a replacement for actual VLM judgement.
- Outcome Sparse uses a privileged per-step simulator success flag and a scripted RRM. Env Sparse is the control for whether RRM adds benefit.
- The adapted CoRe baseline preserves the original weighted FRM storage convention. Replay relabelling can apply (1-alpha) again to affected entries, so the effective structural weighting differs from Outcome Sparse. A corrected comparator is a proposed control, not a completed result here.
- Real Qwen episode verdicts were evaluated in the historical VLM study. The real-VLM pairwise preference code is offline only in this snapshot; online real-VLM RRM integration is not yet present.
- Offline generalisation of the verifier to unseen tasks is not evidence of successful policy learning on those tasks.
- Report each seed, sample-efficiency curves, final evaluation protocol, limitations and uncertainty. Do not conflate 100k exploratory pilots, 200k historical studies and the 500k extension.
