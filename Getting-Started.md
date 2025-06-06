# Getting Started

This guide helps you set up the RL-A2A repository on your machine and run your first experiment.

## Prerequisites

- Python 3.8+
- pip
- [PyTorch](https://pytorch.org/) (recommended)
- [gymnasium](https://gymnasium.farama.org/) or [OpenAI Gym](https://github.com/openai/gym)
- (Optional) CUDA-compatible GPU for acceleration

## Installation Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/KunjShah01/RL-A2A.git
   cd RL-A2A
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Test the installation**
   ```bash
   python tests/run_tests.py
   ```

See the [Installation](Installation) page for detailed installation options.

## Running Your First Experiment

1. **Configure your experiment** in the config file or via command-line arguments.
2. **Train an agent:**
   ```bash
   python train.py --env CartPole-v1 --algo A2A
   ```

See [Training & Evaluation](Training-and-Evaluation) for more details.