# PR-AUC 0.998, and It Only Detects One Attack Family 

**A SOC triage analysis of 1.11 million network flows.**

Every intrusion-detection project reports accuracy. This one asks a different
question: an analyst can read about 100 alerts a day and the tools produce
thousands — **which 100, and what do they miss?**

![The three findings](soc_findings.png)

---

## The finding

| | |
|---|---|
| Model | Gradient-boosted trees on 11 network-flow features |
| Accuracy | 95.4% |
| PR-AUC | 0.998 |
| Attacks caught at a 100-alert budget | **one family — 0 of 1,624 severe attacks** |
| Alerts needed for 90% recall | **84% of all traffic** |

The dataset is 92.9% attack traffic. A model that answers "attack" to everything
scores 92.9% and catches nothing. Once that is accounted for, the headline number
turns out to describe a botnet detector: at 100 alerts per 10,000 flows, all 3,344
alerts were `Botnet_Mirai`, and not one ransomware, theft, malware or backdoor
attack appeared.

**Alerts needed to catch 50% of each family:**

| family | severity | depth |
|---|---|---|
| Botnet_Mirai | 8 | 6.3% |
| DDoS | 6 | 32.1% |
| DoS | 5 | 37.8% |
| Exploitation | 8 | 65.0% |
| Theft_Exfiltration | 10 | 67.9% |
| Ransomware | 10 | 81.5% |
| Benign | — | 95.4% |

The queue is ordered by abundance, not by danger. A 42,000-row botnet family
out-scores a 514-row ransomware family every time, because confidence follows how
much data the model has seen.

---

## Three metrics, three failures hidden

1. **Accuracy** concealed that the model detects one attack family. At a 0.5
   threshold it flags 48% of all benign traffic.

2. **PR-AUC** concealed split leakage. A random train/test split lets near-identical
   flows from the same capture session sit on both sides. Splitting by source file
   instead raises missed attacks from 3,938 to **21,233**, while PR-AUC moves by
   0.008 and notices nothing.

3. **Precision measured on the dataset** concealed the base rate. At a realistic 1%
   attack rate, catching 80% of attacks costs about one false alarm each; catching
   95% costs nineteen. At 0.1%, even the 80% point costs eleven.

---

## Method

1. **Profile** — 1,114,705 rows, 11 features, 15 attack families, 69 fine labels,
   five merged source datasets.
2. **Split** — 70/30, stratified by family and shuffled, because the file is grouped
   in ~56 class blocks.
3. **Baseline** — a model that always says "attack": 92.9% accuracy, zero learning.
4. **Model** — logistic regression, then gradient-boosted trees on log-transformed
   features with a missing-value indicator.
5. **Rank** — score the test set by attack probability, then measure recall and
   false-positive rate at fixed alert budgets.
6. **Re-derive** — translate measured TPR/FPR into precision at realistic attack
   prevalence, without retraining or resampling.
7. **Break down** — per-family recall at a fixed budget, and queue depth per family.
8. **Audit** — repeat the split with `GroupShuffleSplit` on `source_file_id` to
   quantify how much of the score was leakage.

---

## Reproducing

**Kaggle notebook:** [surajshanbhag15/pr-auc-0-998-and-it-only-detects-one-attack-family](https://www.kaggle.com/code/surajshanbhag15/pr-auc-0-998-and-it-only-detects-one-attack-family)

Runtime ~2m 30s on CPU. No GPU required. The notebook downloads nothing — it reads
the SUMO dataset from the Kaggle input mount and runs top to bottom in one pass.

---

## Data

SUMO — Security Unified Multi-Threat Omnibus (Prayash Raj Kushwaha, Kaggle),
harmonised from CICIoT2023, NF-CSE-CIC-IDS2018-v2, NF-ToN-IoT-v2, NF-UNSW-NB15-v2
and NF-BoT-IoT-v2.

**Licence:** the notebook code is Apache 2.0. The dataset's own terms are unknown and
the five source benchmarks retain theirs, so treat the data and its derived results
as research use only.

---

## Limitations

- **92.9% attack rate.** No real network looks like this, so every precision figure
  is a projection, not a measurement.
- **CICIoT2023 supplies 81% of the rows.** This is largely an IoT-traffic model.
- **The main analysis uses a random split.** The group-split result is reported as a
  correction, not as the primary analysis.
- **6.3% of rows** have undefined rate values, 22.5% of benign traffic among them.
- **69 fine labels, smallest class 8 rows** — fine-grained classification is not
  attempted.
- **No timestamps**, so time-to-detect cannot be measured.

## What I would do next

1. Rebuild the budget analysis on the group split — the honest operating point.
2. Train on four source datasets and test on the fifth, to see how much of the score
   is CICIoT2023.
3. Weight the loss by family frequency so rare attacks are not drowned.
4. Close the loop: feed analyst confirmations back into training.

---

*Built as a portfolio project, December 2026.*
