Proximal policy optimization is a reinforcement learning algorithm.
It is used for sequential decision making, making it appropriate for a pong game.

# Architecture and steps

They key idea is to train the AI in order to maximize an advantage.
1. establish two **neural networks**
- **actor** : predicts probability
- **critic** : estimates state value
2. collect information (action, reward, next state...) by interacting with the environment (game service in our case)
3. compute advantage : has the AI touched the ball ? has it scored ?. A **GAE (generalized advantaged estimation)** is used to calculate if the advantage is above average.
4. optimization with a clipped ratio to prevent

Many repetitions are done to train the model.

# Differences with other neural network algorithms

- MLP (Multilayer perceptron) is used to extract information from *tabular data* in order to classify or deduce patterns for prediction. It uses back-propagation and optimization techniques.
- CNN (Convolutional neural network) is used to extract information *grid-shaped* information (typically images).

# See also

[[Stable Baselines3]]
[[PyTorch]]
[[NumPy]]

# Resources

| Type | Ressource | Notes |
| :---: | :--- | :--- |
| 📄 | [PPO](https://en.wikipedia.org/wiki/Proximal_policy_optimization) | Wiki |

Legend: 📄 Doc, 📘 Book, 🎥 Video, 💻 GitHub, 📦 Package, 💡 Blog