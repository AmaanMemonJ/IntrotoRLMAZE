# Reinforcement Learning Maze Agent

A Unity ML-Agents project where an agent learns to find its way out of a maze through trial and error. Built by Amaan Memon and Azish Ahmad Khan.

[Watch the training demo (55 s)](media/maze-agent.mp4)

![Many maze environments training in parallel in Unity](media/maze-poster.webp)

## How it works

- **Environment:** a maze scene built in Unity 2022.3, copied many times so the agent trains on parallel episodes.
- **Agent:** [`Assets/agentcontrol.cs`](Assets/agentcontrol.cs). It observes its position and its distance to the target and picks one of five discrete actions (left, forward, right, backward, nothing).
- **Rewards:** −0.1 for every step, −1 for hitting a wall (episode ends), +100 for reaching the target (episode ends). The step penalty pushes the agent to find the shortest path.
- **Training:** PPO through ML-Agents ([`Assets/Training/maze_runner.yaml`](Assets/Training/maze_runner.yaml)): 2 hidden layers of 256 units, learning rate 1e-3, batch size 512, buffer 5,000, gamma 0.99.

## Results

During training the mean reward rose from about −450 to above +30, and the average episode length fell from over 300 steps to about 20, as the agent learned to go straight for the exit. The trained policy is in `Assets/Training/results/Run 1/My Behavior.onnx`.

## Run it

1. Open the project in Unity 2022.3 (ML-Agents package `com.unity.ml-agents` 2.0.1).
2. Install the Python trainer: `pip install mlagents==0.30.0`.
3. Train from `Assets/Training`:

   ```
   mlagents-learn .\maze_runner.yaml --run-id="Run 1"
   tensorboard --logdir results
   ```

4. Press Play in the Unity editor when the trainer asks for it.
