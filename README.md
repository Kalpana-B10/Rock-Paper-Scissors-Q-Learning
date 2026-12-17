# Rock Paper Scissors Game Using Q-Learning

## 📌 Project Overview

This project implements an AI-based Rock Paper Scissors game using Reinforcement Learning, specifically the Q-Learning algorithm.

Unlike a traditional Rock Paper Scissors game, this AI-based system learns from the player's previous moves and updates its decision-making strategy based on the rewards received during gameplay.

The AI uses the player's last two moves as the current state and selects an action (Rock, Paper, or Scissors) using an epsilon-greedy strategy.

## 🎯 Objectives

- To implement Reinforcement Learning using Q-Learning.
- To develop an AI agent that learns through rewards and penalties.
- To maintain a Q-table for storing state-action values.
- To demonstrate exploration and exploitation in AI decision-making.
- To create an interactive web-based game.

## 🛠️ Technologies Used

- HTML5 – Structure of the game.
- CSS3 – User interface and styling.
- JavaScript – Game logic and Q-Learning implementation.

## 🧠 Algorithm: Q-Learning

Q-Learning is a model-free Reinforcement Learning algorithm that enables an agent to learn the best actions through interaction with its environment.

### State Representation

The state is determined by the player's previous two moves.

Examples:
- rock_rock
- rock_paper
- paper_scissors

There are 9 possible states.

### Action Space

The AI can choose one of three actions:
- Rock
- Paper
- Scissors

### Reward System

- +1: AI wins.
- 0: Draw.
- -1: AI loses.

### Q-Learning Parameters

| Parameter | Value | Description |
|---|---:|---|
| Learning Rate (Alpha) | 0.1 | Controls how much new information updates existing Q-values. |
| Discount Factor (Gamma) | 0.9 | Determines the importance of future rewards. |
| Initial Epsilon | 1.0 | Initial exploration probability. |
| Minimum Epsilon | 0.05 | Minimum exploration probability. |
| Epsilon Decay | 0.995 | Gradually reduces exploration. |

### Q-Learning Update Equation

Q(s,a) = Q(s,a) + α [r + γ max Q(s',a') − Q(s,a)]

Where:
- Q(s,a): Current Q-value.
- α: Learning rate.
- r: Immediate reward.
- γ: Discount factor.
- s': Next state.
- max Q(s',a'): Maximum estimated Q-value for the next state.

## ✨ Features

- Interactive Rock Paper Scissors gameplay.
- AI-based action selection.
- Q-table-based learning.
- Epsilon-greedy exploration and exploitation.
- Dynamic scoreboard.
- Match history.
- Display of AI learning information.
- Reset functionality.

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in a web browser.
4. Select Rock, Paper, or Scissors to play.
5. Observe how the AI updates its Q-values during gameplay.

## 📂 Project Structure

```text
Rock-Paper-Scissors-Q-Learning/
│
├── index.html
└── README.md
```

If CSS and JavaScript are stored in separate files, include them in the project structure as well.

## 🔮 Future Enhancements

- Store learned Q-values using browser local storage.
- Improve learning performance through additional training.
- Add graphical visualizations of Q-table changes.
- Introduce different opponent strategies.

## 👩‍💻 Author

**Your Name**

Department of Information Science and Engineering

Siddaganga Institute of Technology

## 📜 Note

This project is developed for educational purposes to demonstrate the working of Reinforcement Learning and Q-Learning in an interactive game environment.
