# Unit 1: Introduction to Deep Reinforcement Learning (Beginner Notes)

## 1. What is Reinforcement Learning (RL)?

Reinforcement Learning is a type of Machine Learning where an **agent learns by interacting with an environment**.

- The agent takes actions  
- The environment responds  
- The agent receives rewards  
- The agent learns from trial and error  

There is **no labeled data** like in supervised learning. Learning happens from experience.

**Core idea:**  
Learn what actions to take to get the highest total reward over time.

---

## 2. The Reinforcement Learning Framework

RL works as a continuous loop:

1. Agent receives a **state (S)**
2. Agent takes an **action (A)**
3. Environment returns a **reward (R)**
4. Environment moves to a **new state (S′)**

This repeats until the task ends or runs forever.

**Goal of the agent:**  
Maximize the **expected cumulative reward**, also called **expected return**.

---

## 3. Reward Hypothesis

The reward hypothesis says:

> Any goal can be described as maximizing expected cumulative reward.

Because of this:
- The agent does not care about individual rewards
- It cares about **long term total reward**

---

## 4. Markov Property

The Markov Property means:

- The agent only needs the **current state**
- It does not need the full history of past states and actions

Because of this, RL problems are modeled as **Markov Decision Processes (MDPs)**.

---

## 5. State vs Observation

There is a small but important difference.

**State**
- Full information about the environment
- No hidden details  
- Example: Chess board

**Observation**
- Partial information
- Some things are hidden  
- Example: Super Mario Bros screen

In this course, the word **state** is often used for both, but implementations may differ.

---

## 6. Action Space

The action space defines **what actions the agent can take**.

**Discrete action space**
- Finite number of actions  
- Example: left, right, jump

**Continuous action space**
- Infinite possible actions  
- Example: steering angles in self driving cars

Action space matters because different RL algorithms handle different action types.

---

## 7. Rewards and Discounting

Rewards tell the agent if an action was good or bad.

Future rewards are **less certain** than immediate rewards.

To handle this, we use a **discount factor γ (gamma)**:

- γ is between 0 and 1
- Usually between 0.95 and 0.99

**High gamma**
- Agent cares about long term rewards

**Low gamma**
- Agent cares more about short term rewards

Discounted rewards reduce the importance of rewards further in the future.

---

## 8. Types of RL Tasks

**Episodic Tasks**
- Have a clear start and end
- One run is called an episode  
- Example: A game level

**Continuing Tasks**
- No terminal state
- Run forever unless stopped  
- Example: Stock trading agent

---

## 9. Exploration vs Exploitation Trade Off

This is one of the most important ideas in RL.

**Exploration**
- Try new actions
- Learn more about the environment

**Exploitation**
- Use known actions that give good rewards

If the agent only exploits:
- It may miss better rewards

If it only explores:
- It may never perform well

Good RL agents balance both.

---

## 10. Policy π (The Agent’s Brain)

A **policy** decides what action to take in a given state.

Think of it as:



**Deterministic policy**
- Same action every time for a state

**Stochastic policy**
- Outputs probabilities for actions

**Goal of RL training**
- Find the **optimal policy π\***
- The policy that maximizes expected return

---

## 11. Two Main RL Approaches

### Policy Based Methods
- Learn the policy directly
- Output actions or action probabilities
- Example idea: Policy Gradient methods

### Value Based Methods
- Learn a value function
- Value tells how good a state is
- Policy chooses actions leading to high value states
- Example idea: Q Learning

---

## 12. What Makes It “Deep” Reinforcement Learning?

Classic RL:
- Uses tables
- Does not scale to large environments

Deep RL:
- Uses **neural networks**
- Approximates policies or value functions
- Handles high dimensional inputs like images

Example:
- Q table → Neural Network (Deep Q Network)

---

## 13. Why Lunar Lander?

In this course:
- You train an agent to land a spacecraft
- Uses Deep Reinforcement Learning
- Practical example with real training

You will later:
- Train the agent
- Evaluate it
- Upload it to the Hugging Face Hub

---

## One Page Summary

- RL learns from interaction, not labels
- Agent interacts with environment using actions
- Rewards guide learning
- Goal is to maximize expected cumulative reward
- Discounting handles uncertainty in the future
- Exploration and exploitation must be balanced
- Policy decides actions
- Value functions estimate how good states are
- Deep RL uses neural networks to scale RL

