# Flappy Bird RL Agent

A Deep Q-Network (DQN) agent that learns to play Flappy Bird, built with PyTorch and Gymnasium.
It uses experience replay, a target network and epsilon-greedy exploration.

## Setup
    pip install -r requirements.txt

## Usage
    python agent.py flappybirdv0            # watch the saved model
    python agent.py flappybirdv0 --train    # train (overwrites run/flappybirdv0.pt; stop with Ctrl+C)
    python Flappy-bird-gymnasium.py         # play yourself (Space to flap)

## Files
- agent.py: training and testing loop
- dqn.py: Q-network
- experience_replay.py: replay buffer
- parameters.yaml: hyperparameters
- run/: saved model and training log

## Results
Best training episode reward: 105.1 (episode 6133)
