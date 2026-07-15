# NOTES

Experiments performed:

1. Baseline
- BPB: 2.3718

2. AdamW Optimizer
- BPB: 2.3723
- Performance worsened, reverted.

3. Learning Rate = 0.001
- BPB: 2.2725
- Improved over baseline.

4. Learning Rate = 0.0008
- BPB: 2.2504
- Further improvement.

5. Learning Rate = 0.0007
- BPB: 2.2403
- Best result obtained.

Final configuration:
- Learning rate: 0.0007
- Steps: 2000

