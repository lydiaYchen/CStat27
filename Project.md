# Computational Statistics - Project, Spring 2027

The project covers Part II of the course (Regression, Classification and Practical Deep Learning) and counts for **27%** of the final grade. You work on it during the six project labs in weeks 7–9 and 11–13 (week 10 is Exam 1). Each lab has one checkpoint that follows that week's lecture.

You may work **alone or together with one partner** (a group of 2). Partners can write the code and discuss the results together. Decide before the first project lab (week 7), and keep the same setup and partner for all six checkpoints. All points are given per student.

## Dataset

For the moment, checkpoint 1 uses the **California Housing** data (20,640 districts, 8 numeric features, target: median house value). It loads directly with `sklearn.datasets.fetch_california_housing`.

Checkpoints 2–6 use **Fashion-MNIST**: 70,000 grayscale images (28×28 pixels) of clothing items in 10 classes. It loads directly in PyTorch with `torchvision.datasets.FashionMNIST`.

## How it works

At the start of each project lab, the TA walks through a basic Python script for the week's topic. You then extend the script to complete the checkpoint tasks.

Each checkpoint is worth **4.5 points**:
- **In-class check (3 points, individual)**: at the end of each lab, every student completes a short check on the in-class task and their own results. You must be present in the lab to get these points; if you are absent, you lose them even if your partner is there. If you work with a partner, make sure you can explain the work yourself.
- **Completed deliverable (1.5 points, individual)**: every student uploads the notebook on Moodle by **Sunday 23:59** of the same week. Partners may upload the same notebook, with both names at the top.

Six checkpoints × 4.5 points = 27 points = 27% of the final grade. Together with the two exams (30% and 50%) this adds up to 107%: the extra 7% works as a bonus, and the final grade is capped at 100%.

**The project prepares you for Exam 2.** Exam 2 (50%) includes questions based directly on the checkpoints, such as reading a loss curve, choosing an optimizer, counting the parameters of a CNN, or interpreting a confusion matrix. The exam is written without computers or AI, so the best preparation is to do the checkpoints yourself. If you work in a group, make sure both partners write code, not just one.

## Checkpoints

### Checkpoint 1 - Regression (Week 7, Apr 6; due Sunday Apr 11)
- **In class**: load California Housing, split it into training, validation and test sets, and fit a linear regression. Report the mean squared error on the validation set.
- **Deliverable**: add polynomial features of increasing degree and plot training and validation error against the degree. Explain where the model underfits and where it overfits, and which features have the largest coefficients.

### Checkpoint 2 - Logistic Regression (Week 8, Apr 13; due Sunday Apr 18)
- **In class**: load Fashion-MNIST, split it into training, validation and test sets, and show some example images. Fit a logistic (softmax) regression on the pixels.
- **Deliverable**: report test accuracy and the confusion matrix, and discuss which classes are hardest to separate. This model is your baseline for the next checkpoints.

### Checkpoint 3 - Introduction to DL (Week 9, Apr 20; due Sunday Apr 25)
- **In class**: train the basic fully connected network (MLP) from the TA's script and plot the training and validation loss curves.
- **Deliverable**: compare the MLP with your regression baseline using test accuracy and confusion matrices. Change the number of hidden layers or units and explain how accuracy changes.

### Checkpoint 4 - Stochastic Gradient Descent (Week 11, May 4; due Sunday May 9)
- **In class**: train your MLP with plain SGD and plot the loss curves for two learning rates.
- **Deliverable**: compare SGD, SGD with momentum, and Adam, trying at least three learning rates and two batch sizes. Explain which setting works best and why.

### Checkpoint 5 - CNN (Week 12, May 11; due Sunday May 16)
- **In class**: build and train a small CNN (two convolutional layers, pooling, one fully connected layer).
- **Deliverable**: compare your CNN with your best MLP in accuracy, number of parameters and training time. Show some misclassified images and discuss why the model gets them wrong.

### Checkpoint 6 - Autoencoder (Week 13, May 18; due Sunday May 23)
- **In class**: train an autoencoder and show original and reconstructed images side by side.
- **Deliverable**: vary the size of the latent space and report the reconstruction error. Visualize the latent space in 2D (e.g., with PCA or t-SNE) and discuss whether the classes separate.

## Submission

- Every student uploads one Jupyter notebook per checkpoint on Moodle, also when working with a partner. The notebook must run from top to bottom.
- Put short answers to the questions in Markdown cells next to your code and plots.
- Late submissions get 0 of the 1.5 completion points.

## Questions

Ask during the project labs.
