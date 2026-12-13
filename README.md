# makemore
give something, it makes more of it (@Andrej Karpathy)

# Makemore 🧠

### Character-Level Language Model Using Neural Networks

Makemore is a character-level language modelling project implemented using Python and PyTorch.

The objective is to train a neural network to learn patterns from a dataset of names and predict the next character based on the preceding characters.

This project explores the fundamentals of neural networks, character embeddings, multi-layer perceptrons, backpropagation, optimization and Batch Normalization.

The implementation focuses on understanding how a neural network learns meaningful patterns from text data.

## 🚀 Model Architecture

The project implements a Multi-Layer Perceptron (MLP) with the following architecture:

- **Input:** Three preceding characters as context.
- **Character Embedding:** Maps characters into 10-dimensional embedding vectors.
- **Hidden Layer:** 200 neurons with a Tanh activation function.
- **Batch Normalization:** Normalizes hidden-layer activations using learned gain, bias and running statistics.
- **Output Layer:** Predicts probabilities across a vocabulary of 27 characters (a–z and a special end-of-word token).

**Total Trainable Parameters:** 12,297

## ✨ Key Concepts Implemented

- Character-level language modelling.
- Character embeddings and embedding lookup.
- Multi-Layer Perceptrons (MLPs).
- Forward propagation and backpropagation.
- Cross-entropy loss.
- Mini-batch gradient descent.
- Batch Normalization.
- Running mean and standard deviation.
- Weight initialization and Kaiming initialization.
- Learning rate decay.
- Training and validation evaluation.
- Activation distribution and saturation analysis.
- Identifying dead neurons and vanishing gradients.

## ⚙️ Training Configuration

| Hyperparameter | Value |
|---|---|
| Context Length | 3 characters |
| Embedding Dimensions | 10 |
| Hidden Layer Neurons | 200 |
| Vocabulary Size | 27 |
| Total Parameters | 12,297 |
| Batch Size | 32 |
| Training Steps | 200,000 |
| Initial Learning Rate | 0.1 |
| Decayed Learning Rate | 0.01 |
| Optimizer Update | Manual gradient descent |

The learning rate is reduced after the first 100,000 training steps.

The dataset is divided into:

- 80% Training
- 10% Validation
- 10% Testing

## 📊 Training Results

Recorded evaluation results from the notebook:

| Dataset | Cross-Entropy Loss |
|---|---:|
| Training | 2.0669 |
| Validation | 2.1050 |

These are the recorded results from the current notebook run.

## 🔬 Experiments and Observations

During development, several neural network optimization problems were explored:

**1. Tanh Saturation**

Investigated how excessively large pre-activation values cause the Tanh function to saturate near -1 and 1, resulting in very small gradients.

**2. Weight Initialization**

Experimented with weight scaling and initialization to maintain more stable activations during training.

**3. Batch Normalization**

Implemented Batch Normalization with learnable gain and bias parameters and running statistics to stabilize hidden-layer activations.

**4. Activation Analysis**

Used histograms and visualizations to study activation distributions and identify neurons that become inactive.

## 🛠️ Tech Stack

- Python
- PyTorch
- Matplotlib
- Google Colab
- Jupyter Notebook

## 💻 Getting Started

### Run on Google Colab

Open the notebook directly in Google Colab:

[Open Makemore in Google Colab](https://colab.research.google.com/github/harshoswal1/makemore/blob/main/Makemore3.ipynb)

Run the notebook cells sequentially.

### Run Locally

Clone the repository:

```bash
git clone https://github.com/harshoswal1/makemore.git
```

Navigate into the repository:

```bash
cd makemore
```

Install dependencies:

```bash
pip install torch matplotlib notebook
```

Ensure that the `names.txt` dataset is available in the notebook's working directory.

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `Makemore3.ipynb` and execute the cells.

## 🎯 Learning Objective

The primary goal of this project is to understand the mathematical and computational foundations of neural networks and language modelling.

Rather than treating deep learning as a black box, this project explores how neural networks learn representations, calculate predictions, propagate gradients and improve through optimization.

## 🙏 Acknowledgements

Inspired by Andrej Karpathy's **Neural Networks: Zero to Hero** educational series.

This project is part of my journey towards understanding deep learning and building language models from first principles.

---

**Makemore — Learning how machines learn language, one character at a time.**
