# Computational Statistics - Project, Spring 2027

The project covers Part II of the course (Practical Deep Learning) and counts for **25%** of the final grade. You work on it during the five project labs in weeks 8–9 and 11–13 (week 10 is Exam 1). Each lab has one checkpoint that follows that week's lecture.

You work **alone or in a group of 2**. Decide before the first project lab (week 8), and keep the same setup and partner for all five checkpoints.

## Dataset

We use **Fashion-MNIST**: 70,000 grayscale images (28×28 pixels) of clothing items in 10 classes. It loads directly in PyTorch with `torchvision.datasets.FashionMNIST`.

## How it works

At the start of each project lab, the TA walks through a basic Python script for the week's topic. You then extend the script to complete the checkpoint tasks.

Each checkpoint is worth **5 points**:
- **In-class check (3 points, individual)**: before the end of the lab, show the TA your in-class task and explain your results. The TA will ask each student one or two short questions, for example why your loss curve looks the way it does, or what you expect to happen if a hyperparameter changes. In a group, both partners must be able to explain the work; working code alone is not enough. If you are not in class, you lose these 3 points, even if your partner is there.
- **Completed deliverable (2 points, per submission)**: submit one notebook on Moodle (one per group, or your own if you work alone) by **Sunday 23:59** of the same week, with all names at the top.

Five checkpoints × 5 points = 25 points = 25% of the final grade.

**The project prepares you for Exam 2.** Exam 2 (37.5%) includes questions based directly on the checkpoints, such as reading a loss curve, choosing an optimizer, counting the parameters of a CNN, or interpreting a confusion matrix. The exam is written without computers or AI, so the best preparation is to do the checkpoints yourself. If you work in a group, make sure both partners write code, not just one.

## Checkpoints

### Checkpoint 1 - Regression (Week 8, Apr 13; due Apr 19)
- **In class**: load Fashion-MNIST, split it into training, validation and test sets, and show some example images. Fit a logistic (softmax) regression on the pixels.
- **Deliverable**: report test accuracy and the confusion matrix, and discuss which classes are hardest to separate. This model is your baseline for the next checkpoints.

### Checkpoint 2 - Introduction to DL (Week 9, Apr 20; due Apr 26)
- **In class**: train the basic fully connected network (MLP) from the TA's script and plot the training and validation loss curves.
- **Deliverable**: compare the MLP with your regression baseline using test accuracy and confusion matrices. Change the number of hidden layers or units and explain how accuracy changes.

### Checkpoint 3 - Stochastic Gradient Descent (Week 11, May 4; due May 9)
- **In class**: train your MLP with plain SGD and plot the loss curves for two learning rates.
- **Deliverable**: compare SGD, SGD with momentum, and Adam, trying at least three learning rates and two batch sizes. Explain which setting works best and why.

### Checkpoint 4 - CNN (Week 12, May 11; due May 16)
- **In class**: build and train a small CNN (two convolutional layers, pooling, one fully connected layer).
- **Deliverable**: compare your CNN with your best MLP in accuracy, number of parameters and training time. Show some misclassified images and discuss why the model gets them wrong.

### Checkpoint 5 - Autoencoder (Week 13, May 18; due May 23)
- **In class**: train an autoencoder and show original and reconstructed images side by side.
- **Deliverable**: vary the size of the latent space and report the reconstruction error. Visualize the latent space in 2D (e.g., with PCA or t-SNE) and discuss whether the classes separate.

## Submission

- Submit one Jupyter notebook per checkpoint (one per group if you work in a pair) on Moodle. The notebook must run from top to bottom.
- Put short answers to the questions in Markdown cells next to your code and plots.
- Late submissions get 0 of the 2 completion points.

## Questions

Ask during the project labs.
