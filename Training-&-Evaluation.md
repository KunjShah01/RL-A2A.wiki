# Training & Evaluation

This section guides you through training RL agents and evaluating their performance.

---

## Training

1. **Prepare config file** or use CLI arguments.
2. **Start training:**
   ```bash
   python train.py --env CartPole-v1 --algo A2A
   ```

3. **Monitor Progress:**
   - Use TensorBoard or view logs in `logs/`.
   - Checkpoints are saved periodically.

## Evaluation

After training, evaluate the agent:

```bash
python eval.py --env CartPole-v1 --model-path path/to/checkpoint.pth
```

- Metrics: Average reward, episode length, success rate.
- Visualizations: Reward curves, loss curves.

## Saving & Loading Models

- Models saved as `.pth` files.
- Can resume training or run inference.

## Tips

- Tune hyperparameters for best performance.
- For reproducibility, fix random seeds.

For advanced evaluation, see [Experimentation & Customization](Experimentation-and-Customization).