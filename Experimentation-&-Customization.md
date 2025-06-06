# Experimentation & Customization

This section explains how to extend RL-A2A for custom use cases.

---

## Adding New Environments

- Create a new wrapper in `environments/`.
- Register with the agent via config.

## Implementing Custom Algorithms

- Add new files to `algorithms/`.
- Follow the modular API for compatibility.

## Custom Policy Architectures

- Define new models in `agents/`.
- Support for MLP, CNN, attention-based networks, etc.

## Advanced Features

- Multi-agent setups.
- Distributed training (if implemented).
- Custom reward shaping.

## Logging & Visualization

- Integrate with custom logging backends.
- Export results for publication-quality plots.

---

For code examples, see the [examples/](../tree/main/experiments) directory.