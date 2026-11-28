# Stage 4 - Controlled feature ablation: scientific interpretation report

*Generated 2026-11-28 09:55 UTC from the saved result files; every number below is read from them.*

## 1. Scope and protocol
- Data: PaySim, a **synthetic** simulator dataset; the five 'banks' are **simulated** clients (Stage 2). Nothing here says anything about real banks or real-world fraud detection.
- **Validation only.** The test split was neither loaded, scored, nor used to choose anything (runtime guard + file-access log). Metrics below are validation metrics; thresholds were chosen on the same validation set, so precision/recall/F1/MCC/FPR are *optimistic* for that threshold (AP and ROC-AUC are threshold-free).
- Training configuration (read from Stage 3: /content/drive/MyDrive/FedFin-RAG/Stage_03_FL_Baselines/outputs_full/experiment_config.json (the configuration the Stage 3 run actually used)): MLP hidden [64, 32], dropout 0.1, adamw lr 0.001, batch 4096, positive class weight 100.000 (clipped, from training labels), centralized/local epochs 20, FedAvg rounds 20 x 1 local epoch, 5/5 clients each round, seed 42.
- Feature configurations (resolved by name): **A** = 14 features (Reference - all existing 14 encoded features); **B** = 10 features (Sender-balance ablation - remove the four sender-balance features (destination-side balance features are RETAINED)); **C** = 6 features (Transaction-only - amount and the five transaction-type one-hot features); **D** = 8 features (Reduced old-balance + type set (NOT purely pre-transaction; contains oldbalanceOrg) - amount, sender old balance, masked destination old balance, transaction type (still contains oldbalanceOrg)).
- Each configuration trains B1 (centralized), five B2 local-only models, and B3 (Flower FedAvg). B2 models are scored on the common **global** validation set (a transfer diagnostic; no per-bank validation split exists).
- Single training seed; the model's first-layer shape (and therefore its random initialisation) necessarily differs between configurations.

## 2. Validation results

| config | features | model | AP (PR-AUC) | ROC-AUC | precision | recall | F1 | MCC | FPR |
|---|---|---|---|---|---|---|---|---|---|
| A | 14 | B1_centralized | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 1.0000 | 0.00000 |
| A | 14 | B2_local_alpha | 0.9967 | 0.9999 | 0.9982 | 0.9911 | 0.9946 | 0.9946 | 0.00000 |
| A | 14 | B2_local_beta | 0.9981 | 1.0000 | 1.0000 | 0.9857 | 0.9928 | 0.9928 | 0.00000 |
| A | 14 | B2_local_gamma | 0.9911 | 0.9946 | 1.0000 | 0.9911 | 0.9955 | 0.9955 | 0.00000 |
| A | 14 | B2_local_delta | 0.9959 | 1.0000 | 0.9964 | 0.9857 | 0.9910 | 0.9910 | 0.00000 |
| A | 14 | B2_local_epsilon | 0.9911 | 0.9924 | 1.0000 | 0.9875 | 0.9937 | 0.9937 | 0.00000 |
| A | 14 | B3_fedavg | 1.0000 | 1.0000 | 0.9982 | 1.0000 | 0.9991 | 0.9991 | 0.00000 |
| A | 14 | B2_macro_average | 0.9946 | 0.9974 | 0.9989 | 0.9882 | 0.9935 | 0.9935 | 0.00000 |
| A | 14 | B2_size_weighted_average | 0.9947 | 0.9978 | 0.9987 | 0.9885 | 0.9936 | 0.9936 | 0.00000 |
| B | 10 | B1_centralized | 0.6847 | 0.9667 | 0.9456 | 0.6518 | 0.7717 | 0.7850 | 0.00002 |
| B | 10 | B2_local_alpha | 0.6773 | 0.9653 | 0.9672 | 0.6321 | 0.7646 | 0.7818 | 0.00001 |
| B | 10 | B2_local_beta | 0.5878 | 0.9608 | 0.9858 | 0.4946 | 0.6587 | 0.6982 | 0.00000 |
| B | 10 | B2_local_gamma | 0.6524 | 0.9663 | 0.9444 | 0.6071 | 0.7391 | 0.7571 | 0.00002 |
| B | 10 | B2_local_delta | 0.6345 | 0.9573 | 0.9855 | 0.6071 | 0.7514 | 0.7734 | 0.00001 |
| B | 10 | B2_local_epsilon | 0.4983 | 0.8863 | 0.9790 | 0.5000 | 0.6619 | 0.6995 | 0.00001 |
| B | 10 | B3_fedavg | 0.6729 | 0.9655 | 0.9572 | 0.6393 | 0.7666 | 0.7822 | 0.00002 |
| B | 10 | B2_macro_average | 0.6101 | 0.9472 | 0.9724 | 0.5682 | 0.7152 | 0.7420 | 0.00001 |
| B | 10 | B2_size_weighted_average | 0.6246 | 0.9529 | 0.9709 | 0.5820 | 0.7259 | 0.7506 | 0.00001 |
| C | 6 | B1_centralized | 0.1720 | 0.9151 | 0.6970 | 0.1643 | 0.2659 | 0.3382 | 0.00004 |
| C | 6 | B2_local_alpha | 0.1359 | 0.9135 | 0.6636 | 0.1268 | 0.2129 | 0.2899 | 0.00004 |
| C | 6 | B2_local_beta | 0.1181 | 0.9109 | 0.9254 | 0.1107 | 0.1978 | 0.3200 | 0.00001 |
| C | 6 | B2_local_gamma | 0.1730 | 0.9142 | 0.6970 | 0.1643 | 0.2659 | 0.3382 | 0.00004 |
| C | 6 | B2_local_delta | 0.0762 | 0.9049 | 0.5821 | 0.0696 | 0.1244 | 0.2012 | 0.00003 |
| C | 6 | B2_local_epsilon | 0.0044 | 0.8132 | 0.0127 | 0.0375 | 0.0189 | 0.0208 | 0.00174 |
| C | 6 | B3_fedavg | 0.1687 | 0.9139 | 0.6970 | 0.1643 | 0.2659 | 0.3382 | 0.00004 |
| C | 6 | B2_macro_average | 0.1015 | 0.8913 | 0.5761 | 0.1018 | 0.1640 | 0.2340 | 0.00037 |
| C | 6 | B2_size_weighted_average | 0.1105 | 0.8985 | 0.6110 | 0.1077 | 0.1767 | 0.2503 | 0.00025 |
| D | 8 | B1_centralized | 0.8433 | 0.9998 | 0.9264 | 0.6964 | 0.7951 | 0.8031 | 0.00003 |
| D | 8 | B2_local_alpha | 0.7305 | 0.9990 | 0.8316 | 0.6964 | 0.7580 | 0.7609 | 0.00008 |
| D | 8 | B2_local_beta | 0.5749 | 0.9970 | 0.6853 | 0.5911 | 0.6347 | 0.6362 | 0.00016 |
| D | 8 | B2_local_gamma | 0.6756 | 0.9994 | 0.6605 | 0.5768 | 0.6158 | 0.6170 | 0.00018 |
| D | 8 | B2_local_delta | 0.5990 | 0.9989 | 0.5007 | 0.6786 | 0.5762 | 0.5826 | 0.00040 |
| D | 8 | B2_local_epsilon | 0.6147 | 0.9991 | 0.8091 | 0.5071 | 0.6235 | 0.6404 | 0.00007 |
| D | 8 | B3_fedavg | 0.7190 | 0.9993 | 0.7996 | 0.6911 | 0.7414 | 0.7432 | 0.00010 |
| D | 8 | B2_macro_average | 0.6389 | 0.9987 | 0.6974 | 0.6100 | 0.6416 | 0.6474 | 0.00018 |
| D | 8 | B2_size_weighted_average | 0.6472 | 0.9987 | 0.6875 | 0.6245 | 0.6457 | 0.6506 | 0.00019 |

## 3. Effect of removing features (paired bootstrap over validation rows, n=100)
The bootstrap resamples validation transactions only; it measures evaluation-sampling uncertainty (the validation set has few frauds) and **not** training-seed variability. With one seed, small differences should not be treated as established.

| family | config | AP | AP 95% CI | change vs A | 95% CI of change | reading |
|---|---|---|---|---|---|---|
| B1 centralized | A | 1.0000 | [1.0000, 1.0000] | - | - | reference |
| B1 centralized | B | 0.6847 | [0.6495, 0.7248] | -0.3153 | [-0.3505, -0.2752] | lower than A (CI excludes 0) |
| B1 centralized | C | 0.1720 | [0.1467, 0.2127] | -0.8280 | [-0.8533, -0.7873] | lower than A (CI excludes 0) |
| B1 centralized | D | 0.8433 | [0.8214, 0.8702] | -0.1567 | [-0.1786, -0.1298] | lower than A (CI excludes 0) |
| B2 local-only (macro of 5) | A | 0.9946 | [0.9912, 0.9979] | - | - | reference |
| B2 local-only (macro of 5) | B | 0.6101 | [0.5726, 0.6511] | -0.3845 | [-0.4213, -0.3424] | lower than A (CI excludes 0) |
| B2 local-only (macro of 5) | C | 0.1015 | [0.0841, 0.1314] | -0.8930 | [-0.9096, -0.8649] | lower than A (CI excludes 0) |
| B2 local-only (macro of 5) | D | 0.6389 | [0.6054, 0.6757] | -0.3556 | [-0.3889, -0.3179] | lower than A (CI excludes 0) |
| B3 FedAvg | A | 1.0000 | [0.9999, 1.0000] | - | - | reference |
| B3 FedAvg | B | 0.6729 | [0.6391, 0.7124] | -0.3270 | [-0.3609, -0.2876] | lower than A (CI excludes 0) |
| B3 FedAvg | C | 0.1687 | [0.1434, 0.2077] | -0.8313 | [-0.8566, -0.7923] | lower than A (CI excludes 0) |
| B3 FedAvg | D | 0.7190 | [0.6894, 0.7536] | -0.2810 | [-0.3106, -0.2464] | lower than A (CI excludes 0) |

### Automatically generated observations (descriptive, no causal claim)
- B1 centralized: validation AP ranks the configurations A (1.000) > D (0.843) > B (0.685) > C (0.172).
- B2 local-only (macro of 5): validation AP ranks the configurations A (0.995) > D (0.639) > B (0.610) > C (0.102).
- B3 FedAvg: validation AP ranks the configurations A (1.000) > D (0.719) > B (0.673) > C (0.169).
- Config B (10 features): B1 AP 0.6847 vs 1.0000 in A; B3 AP 0.6729 vs 1.0000 in A; B3 - B1 gap -0.0117 here vs -0.0000 in A.
- Config C (6 features): B1 AP 0.1720 vs 1.0000 in A; B3 AP 0.1687 vs 1.0000 in A; B3 - B1 gap -0.0032 here vs -0.0000 in A.
- Config D (8 features): B1 AP 0.8433 vs 1.0000 in A; B3 AP 0.7190 vs 1.0000 in A; B3 - B1 gap -0.1243 here vs -0.0000 in A.

## 4. Limitations and cautions (read before using these results)
1. **PaySim is synthetic.** Results show how these models behave on a simulator, not on real bank data. High validation scores do not demonstrate real-world fraud-detection ability.
2. **Configuration D still contains `oldbalanceOrg`.** In PaySim the pattern `oldbalanceOrg == amount` is an observed, simulator-specific fraud signature (accounts drained in one transaction). D is therefore *not* a leakage-free or 'honest' pre-transaction baseline: it may score well because the simulator's artefact is still available. Only C removes every balance feature.
3. **B is only a sender-balance ablation.** It still retains destination-side balance features (and anything derived from them), so a drop or non-drop in B cannot be read as 'balances do not matter'.
4. C vs D vs B differ in several features at once; the comparison is a structured set of ablations, not a one-factor-at-a-time causal attribution. Features are correlated (e.g. `oldbalanceOrg`, `newbalanceOrig` and the derived change/error features).
5. Single seed, validation set only; the validation set has few fraud rows, so AP is noisy. The bootstrap CI covers only evaluation sampling. A temporal shift between train/validation/test exists in the chronological split; conclusions on validation may not carry over to later periods.
6. B1/B2/B3 use matched data passes but different numbers of optimizer steps, so B1 vs B3 differences mix federation with optimisation schedule (see Stage 3 README).
7. FedAvg here provides no formal privacy guarantee. B2 results are transfer diagnostics on global validation data.
8. The test split was not used, so no statement about final test performance is made or implied; any later test evaluation must use a configuration fixed in advance, not chosen from these tables.

## 5. Files
`tables/*.csv` (all metrics, per-client metrics, bootstrap), `figures/*.png` (8 figures, 300 dpi), `config_<X>/` (checkpoints, validation predictions, thresholds, histories), `gate/` (Stage 3 reference check), `data_integrity_report.json`, `stage4_resolved_config.json`, `file_access_log.json`, `run_log.txt`.