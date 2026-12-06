# Neural Networks (Intuition Only)

**One-line definition:** A neural network is a stack of simple math units (neurons) that transform inputs into useful outputs by adjusting weights during training.

## Why it matters for agents

LLMs are giant neural networks. You do not need the math, but you need the mental model: input → layers → prediction.

## Analogy

Think of a factory line:

1. Raw materials enter (**input**)
2. Workers at each station transform them (**hidden layers**)
3. A finished product comes out (**output**)
4. Managers adjust how each station works when quality is bad (**training / weight updates**)

## Simple structure

```mermaid
flowchart LR
  input[Input_layer] --> hidden1[Hidden_layer]
  hidden1 --> hidden2[Hidden_layer]
  hidden2 --> output[Output_layer]
```

Key words (plain English):

- **Neuron:** a tiny calculator
- **Weight:** how strongly one neuron listens to another
- **Bias:** a small push that helps the neuron fire
- **Forward pass:** data moves input → output to make a prediction
- **Loss:** how wrong the prediction was
- **Backpropagation:** send the error backward and nudge weights to improve next time

## Concrete example

Handwritten digit recognition:

- Input: pixels of an image of “7”
- Hidden layers: detect edges, curves, loops
- Output: probabilities for digits 0–9
- If it guesses “1”, training nudges weights so “7” becomes more likely next time

## What you do *not* need right now

- Calculus proofs
- Implementing backprop from scratch
- Knowing every activation function

## Common mistakes

- Thinking “neural network” always means ChatGPT (many smaller networks exist)
- Believing deeper is always better without enough data/compute
- Mixing up network architecture with the prompt you write

## Quick check

Q: What changes during training?  
A: Mostly the weights (and biases). The architecture stays the same unless you redesign it.

## Next

→ [Self-Supervised Learning](04-self-supervised-learning.md)

[Back to roadmap](../00-roadmap.md)
