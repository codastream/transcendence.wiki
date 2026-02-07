Proximal policy optimization is a reinforcement learning algorithm.
It was first developed by OpenAI in 2017.
It can learn from a dynamic environment, making it appropriate for a pong game where data are evolving.

# Architecture and steps

They key idea is to train the AI in order to maximize an advantage.
1. establish two **neural networks**
- **actor** : predicts probability of an action
- **critic** : estimates state value
2. collect information (action, **reward**, next state...) by interacting with the environment (game service in our case). Reward ponderation can be as follow for a pong game : +1 for scoring, -1 for missing the ball, +0.1 for touching it.
3. compute advantage : A **GAE (generalized advantaged estimation)** is used to calculate if the advantage is above average.
4. optimization with a clipped ratio to prevent brutal policy changes. A loss function is applied, taking into account the probability ratio and estimated advantage. Not fully understood here, but check this [article](https://neptune.ai/blog/understanding-gradient-clipping-and-how-it-can-fix-exploding-gradients-problem) for more info.
5. iterations : many repetitions are done to train the model.

# Differences with other supervised algorithms

The key point for building a pong model is that the dataset is not fixed : such variables as ball position, speed and opponent paddle position are evolving through time.

- A2C : only one neural network for actor and critic, but less stable than PPO.
- TRPO : Trust Region Policy Optimization : stable but complex to implement

# Differences with other neural network algorithms

- DQN (Deep-Q network) combines Q-learning (value based learning) with neural network.
- MLP (Multilayer perceptron) is used to extract information from *tabular data* in order to classify or deduce patterns for prediction. It uses back-propagation and optimization techniques.
- CNN (Convolutional neural network) is used to extract information *grid-shaped* information (typically images).
- RNN (Recurrent neural network) and LSTM (Long Short term memory) are used to extract sequencial information(time,text).

# Known limitations

PPO is sensitive to hyperparameters (batch size, learning rate, epsilon clipping parameter ...), which can be balanced with attention mechanisms, curriculum learning or distributed PPO. However, a pong game, even with customizations, remains pretty basic.

# See also

[[Stable Baselines3]]
[[PyTorch]]
[[NumPy]]

# Resources

| Type | Ressource | Notes |
| :---: | :--- | :--- |
| 📄 | [PPO](https://en.wikipedia.org/wiki/Proximal_policy_optimization) | Wiki |

Legend: 📄 Doc, 📘 Book, 🎥 Video, 💻 GitHub, 📦 Package, 💡 Blog