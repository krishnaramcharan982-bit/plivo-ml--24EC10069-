## Run 5 - Learning Rate 0.0007

Change:
- Learning rate changed to 0.0007

Result:
- BPB = 2.2403

Conclusion:
- Best result obtained so far.## Run 4 - Learning Rate 0.0008

Change:
- Learning rate = 0.0008

Result:
- BPB = 2.2504

Conclusion:
- Better than lr=0.001 (2.2725).
- This is the current best model.# Run 1 – Baseline

Learning Rate: 3e-4
BPB: 2.3718

Conclusion:
Baseline model.

---

# Run 2 – AdamW

Change:
- Adam → AdamW
- weight_decay=0.01

BPB: 2.3723

Conclusion:
Performance worsened.
Reverted.

---

# Run 3 – Learning Rate

Change:
- Learning Rate: 3e-4 → 1e-3

BPB: 2.2725

Conclusion:
Significant improvement.
Kept this configuration.
